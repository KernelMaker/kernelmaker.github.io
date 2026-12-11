---
layout: post
title: "PostgreSQL Internals: The Hidden Cost of Idle Connections"
---

Imagine 10,000 PostgreSQL sessions sitting idle, not executing a single SQL statement. Can they slow down new connections, or even cause connection timeouts?

The answer is yes. In fact, they can even lead to connection timeouts of 10 seconds or more.

We came across this issue while helping one of our Alibaba Cloud RDS for PostgreSQL customers troubleshoot a production issue.

To understand why, let's walk through the lifecycle of a PostgreSQL connection and see how the `postmaster` can become a bottleneck.

## 1. When Does a Connection Need the Postmaster?

The `postmaster` is the main process of PostgreSQL. On Linux, a new TCP connection first enters the kernel's accept queue. The `postmaster` accepts the connection and creates a dedicated backend process for it. Everything from authentication and SQL execution to waiting for the next command from the client is handled by this backend. When the client disconnects, the backend exits, and it is the `postmaster`'s job again to reap it.

Accepting new connections, launching parallel workers, and reaping child processes are all coordinated by the same event loop in the `postmaster`. The following figure shows how its main loop, `ServerLoop()`, handles these tasks.

<img src="/public/images/2026-12-11/1.jpg" alt="image-1"/>

`WaitEventSetWait()` returns a batch of events. The `postmaster` processes them one by one, going through the following four steps for each event.

1. **Check for pending shutdown or reload requests.** If there is a request to shut down the instance or reload its configuration, handle it first.
2. **Reap exited child processes.** When a child process exits, the kernel sends a `SIGCHLD` signal. The signal handler sets a flag and wakes up the event loop. When the `postmaster` sees the flag, it repeatedly calls `waitpid(-1, ..., WNOHANG)` until all currently exited child processes have been reaped.
3. **Process requests from child processes.** For example, a backend executing a parallel query can register parallel workers. The `postmaster` handles these requests at this step and launches the workers, subject to available slots, after processing the entire batch of events. When these workers exit, they are also reaped in Step 2.
4. **Accept a new connection.** If the current event indicates that a listening socket is ready, the `postmaster` accepts one connection from the accept queue and launches a backend process to serve the client.

## 2. Two Questions

### 2.1 How Expensive Is It to Reap a Child Process?

When a client disconnects, its backend process exits, and the Linux kernel sends a `SIGCHLD` signal to its parent, the `postmaster`. At this point, most of the backend's resources have already been released, but the kernel still keeps its PID and exit status for the parent to collect. Until then, it remains a zombie process. The `postmaster` also needs to examine the exit status to determine whether the backend has crashed and release the child process slot allocated to it by PostgreSQL.

So how does the `postmaster` know which child process to reap?

It calls `waitpid(-1, &status, WNOHANG)` in its event loop. Here, `-1` means that it can wait for any of its child processes.

Taking the upstream Linux 5.10.134 implementation as an example, the kernel function `do_wait_thread()` traverses the caller's child process list from the beginning, checking the state of each child. Once it finds an exited child that can be reaped, it reaps the child and returns its PID and exit status to the `postmaster`. Each call returns only one PID, so the next call starts searching from the beginning of the list again.

This is where idle connections come into the picture.

When Linux creates a child process, it appends it to the end of its parent's child process list. If we establish 10,000 idle sessions first and then open a short-lived connection, the backend of this new connection will be placed after those 10,000 still-running backends. When it exits, the kernel has to go through all those backends before finding it.

Even after reaping the last exited child, the `postmaster` makes another `waitpid()` call. Those idle backends are still there, so the kernel has to scan the entire list before returning 0.

`WNOHANG` avoids waiting for another child to exit, but the search itself still consumes CPU time.

We ran an experiment to see how much difference this makes.

During the test, 32 clients repeatedly connected to the database over TCP, authenticated, executed a `SELECT 1`, and disconnected. We fixed the target rate at 100 new connections per second. We first ran a baseline test, then repeated the test with 10,000 authenticated sessions sitting idle, and finally closed those idle sessions and ran the baseline again.

Each run lasted 20 seconds, and **all three runs completed exactly 2,043 short-lived connections.**

<img src="/public/images/2026-12-11/2.jpg" alt="image-2"/>

With the same number of connections handled, the CPU cost of the `postmaster` increased by nearly 10 times, with almost all of the increase coming from kernel-mode CPU time.

To find out where that CPU time was spent, we ran another experiment at around 1,000 new connections per second and used `perf` to profile the `postmaster` for 12 seconds under each of the two conditions.

Going from zero to 10,000 idle sessions, the percentage of CPU samples with `wait4` in their call stacks increased from **1.8% to 83.5%**.

### 2.2 How Does the Order of Operations in the Main Loop Affect New Connections?

Let's go back to the first figure.

For each event it processes, the `postmaster` checks for exited child processes in Step 2 before checking whether there is a new connection to accept in Step 4.

This ordering allows child process reaping to jump the queue: even if a new connection is already waiting, a backend that exits later may still be handled first.

How exactly does this happen? Let's look at the following figure.

<img src="/public/images/2026-12-11/3.jpg" alt="image-3"/>

Suppose clients A and B connect in that order, and both are waiting in the accept queue of the same listening socket.

`WaitEventSetWait()` returns and tells the `postmaster` that the socket is ready. When the `postmaster` checks the child exit flag in Step 2, the flag is clear.

Just after this check, but before accepting A, the backend serving client X exits. The `SIGCHLD` handler sets the child exit flag. The `postmaster` continues processing the current event and accepts A. B is still waiting.

In the next iteration, B is still in the queue, so the listening socket remains ready. The `postmaster` does not need another incoming connection to wake it up.

However, it goes through Step 2 again, and this time the child exit flag is set. It calls `waitpid()` to reap X before accepting B.

If several backends have exited by this point, B has to wait until the entire batch of exited children has been reaped.

This is how the child reaping overhead we measured in the previous section translates into additional waiting time for B.

## 3. Can It Actually Lead to Connection Timeouts?

Waiting a little longer is one thing. But can a client really wait for 10 seconds and still fail to establish a database connection?

We kept the 10,000 idle sessions open and ran clients on another machine. Each client repeatedly connected to the database, executed a `SELECT 1`, disconnected, and immediately connected again. We set the client-side connection timeout to 10 seconds and gradually increased the number of concurrent clients to see when timeouts would start to occur.

At 4,352 concurrent clients, connection timeouts occurred in all three test runs.

Out of 129,848 connection attempts, **1,050 (0.81%) failed to establish a connection within 10 seconds.**

An application connection timeout affects an individual request. What concerns me more is HA health checks.

If a health check also establishes a new database connection every time it runs, it may end up waiting in the same queue as application connections and timing out along with them.

The primary may still be running, but from the health check's perspective, it is unreachable. If the HA system interprets several consecutive failures as a primary failure, it could trigger an unnecessary failover.

### Making It Easier to Reproduce (and More Realistic)

Having 4,352 clients continuously connecting and disconnecting may sound a bit extreme. But in production, we sometimes have far fewer clients running SQL statements that use parallel execution.

A single SQL statement can cause the `postmaster` to launch several parallel workers. Some of these queries finish in just a few tens of milliseconds. The client connection remains open, but the workers have already exited and are waiting to be reaped by the `postmaster`. When the same client runs another such query, another batch of child processes needs to be launched and reaped.

```
max_parallel_workers_per_gather = 64
max_parallel_workers = 256
max_worker_processes = 272
```

With this configuration, we were able to reproduce 10-second connection timeouts with just **256 concurrent clients**.

## 4. Summary

This is not just a theoretical concern.

More people are using PostgreSQL, and we are asking it to do more than ever. Even AI agents are now using it.

A situation we often encounter in production is that an instance already has a large number of long-lived connections that are mostly idle, and a sudden burst of traffic brings in many short-lived connections. In this situation, child process reaping alone can keep the `postmaster` busy enough to delay the acceptance of new connections.

What can we do about it?

1. **On the application side, reuse connections whenever possible.** From what we have observed, however, this is becoming increasingly difficult in practice. There are already many different application scenarios, and now people are also interacting with databases through AI agents without writing the connection management code themselves. Details such as how many connections a request opens and whether those connections can be reused for the next request are easily overlooked.

2. **On the database side, use connection pooling** as a buffer to reduce the number of connections that PostgreSQL actually needs to maintain.

3. **At the PostgreSQL kernel level,** I think there is also quite a bit of room for improvement. There are three questions I would like to explore first.

   - **Can we reap child processes in batches?**

     Currently, as long as `waitpid()` keeps finding exited child processes, the `postmaster` keeps reaping them. If there are already new connections waiting in the accept queue, could we reap a batch of children, accept a connection, and then come back to reap the rest?

   - **With a large number of existing connections, is it still worth launching so many parallel workers for a short query?**

     Currently, the optimizer charges a fixed `parallel_setup_cost` for each `Gather` or `Gather Merge` node. Whether the instance has 100 or 10,000 connections, this cost remains the same. If we also took into account the current number of connections and the number of workers planned to be launched, would the optimizer make better decisions for these short queries?

   - **Can we have a pool of parallel workers as well?**

     For queries like those mentioned earlier, which finish in just a few tens of milliseconds, could we keep the workers alive after a query finishes and reuse them for the next parallel query? This would save the `postmaster` from having to launch and reap another batch of processes.

One last point worth mentioning: Linux 5.13 introduced an optimization to `waitpid()`. When the parent specifies the PID of the child it wants to wait for, the kernel can locate that child directly, reducing the search complexity from O(n) to O(1).

However, the `postmaster` calls `waitpid(-1, ...)`, meaning that any exited child can be reaped. On this path, the kernel still needs to traverse the child process list.

To benefit from this optimization, the `postmaster` itself would also need to change. Currently, when it receives a `SIGCHLD` signal, it only records the fact that a child process has exited. To reap children by PID, it would first need a reliable way to identify exactly which child processes have exited.

