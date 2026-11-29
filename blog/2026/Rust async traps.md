---
unlisted: false
date: 2026-05-01
tags:
  - Programming
---

# Rust Async Traps

<!-- truncate -->



## Blocking scheduler thread

Async runtime schedules async tasks on threads. When an async task suspends, the thread can run other async tasks.

But it requires the async task to cooperatively suspend (`.await`). An async task can keep running without `.await` for long time, and the async runtime cannot force-suspend it. Then a scheduler thread will be kept occupied. This is called **blocking the scheduler thread**. 

When a scheduler thread is blocked, it reduces overall concurrency and reduces overall performance. And it may cause deadlock.

The normal sleep `std::thread::sleep` and normal locking `std::sync::Mutex` will block thread using OS functionality. When a thread is blocked by OS, async runtime don't know about it. In Tokio, use `tokio::sync::Mutex` for mutex and `tokio::time::sleep` and sleep. They will cooperatively pause and avoid that issue.

That issue is not limited to only locking and sleep. It also involves networking and all kinds of IOs. So Tokio provides its own set of IO functionalities, and you have to use them when using Tokio for max performance.

Note that using blocking mutex in async function is ok if locking is brief (just used for protecting mutable data from data race). Blocking mutex is actually faster than async mutex for protecting data structure.

Also, heavy computation work without `.await` point is also blocking. The async runtime cannot force-suspend the heavy computation if it doesn't cooperatively `.await`. 

Tokio also supports an "escape hatch". The task spawned by [`spawn_blocking`](https://dtantsur.github.io/rust-openstack/tokio/task/fn.spawn_blocking.html) runs in another thread pool and won't block the normal scheduler thread. The code that does non-async blocking or heavy compute work should be run in `spawn_blocking`.

The [`futures::executor::block_on`](https://docs.rs/futures/latest/futures/executor/fn.block_on.html) should not directly be called in async task.

### Deadlock caused by blocking scheduler thread

[How to deadlock Tokio application in Rust with just a single mutex](https://turso.tech/blog/how-to-deadlock-tokio-application-in-rust-with-just-a-single-mutex)

[Why do I get a deadlock when using Tokio with a std::sync::Mutex?](https://stackoverflow.com/questions/63712823/why-do-i-get-a-deadlock-when-using-tokio-with-a-stdsyncmutex)


## Cancellation safety

In Rust, a future can be dropped. When it's dropped, its async code stops executing in an await point. This is called cancellation. It's a **implicit exit** mechanism. The control flow of it is not obvious in code.

Note it cancels the future, not the IO. Cancelling a future just stops the async code from running (and drop related data). The already-done IO operations won't be cancelled. (The written files won't be magically rolled back. The sent packets won't be magically withdrawn.)

Cancellation is not the only implicit exit mechanism. Panic is another implicit exit mechanism. And in the languages that have exceptions (Java, JS, Python, etc.), exception is another implicit exit mechanism.

However, **exceptions and panics are often logged, but future cancel is often not logged**. Although panic is implicit code control flow, it's often explicit in logs. It's easy to debug because it's visible in log. But a future cancel by default logs nothing. Debugging future cancel issue is much harder than debugging panics.

| Exception and panic                               | Rust future cancellation                                              |
| ------------------------------------------------- | --------------------------------------------------------------------- |
| Implicit control flow of exiting function.        | Implicit control flow of exiting async code.                          |
| Often logged. Easy to notice.                     | Not logged by default. Hard to notice.                                |
| Propagates from inside to outside. Can be caught. | Propagates from outside to inside. Can be "caught" by `tokio::spawn`. |

The cancellation "catch": normally when the parent future cancels, the inner futures are also cancelled. It propagates from outside to inside. The `tokio::spawn` can stop that propagation. Although `JoinHandle` is `Future`, dropping it won't cancel the spawned task. So if you want to avoid cancellation, wrap it in `tokio::spawn` (and don't call `JoinHandle::abort`).

Rust makes async cancellation implicit. Upside and downside:

- When you do want cancellation, then the implicit cancellation is convenient. No need to manually select on cancellation all over the places. Every `.await` point can cancel.
- When you don't want cancellation, then the implicit cancellation is a trap. It causes bugs and leave no log by default.

Two examples of cancellation issues: [Alan tries to cache requests, which doesn't always happen](https://rust-lang.github.io/wg-async/vision/submitted_stories/status_quo/alan_builds_a_cache.html), [Barbara gets burned by select](https://rust-lang.github.io/wg-async/vision/submitted_stories/status_quo/barbara_gets_burned_by_select.html)

See also: [Dealing with cancel safety in async Rust](https://rfd.shared.oxide.computer/rfd/400), [Cancelling async Rust](https://sunshowers.io/posts/cancelling-async-rust/)

There is another kind of "cancel": doesn't drop the future but does not `poll` the future. This is also dangerous. Elaborated below.

Related: [cancel_safe_futures](https://docs.rs/cancel-safe-futures/latest/cancel_safe_futures/) crate

### Rust future is just data by default

If you calls an async function, but don't do anything to the future (don't `.await`, don't `spawn` etc.), it's also cancellation. In Rust, futures are just data.

The word "future" has very different meaning in Java. In Java, when obtaining a `CompletableFuture`, the task should be already running.

### Common sources of cancellation in Tokio

- `tokio::select!`. When one branch is selected, the futures of other branches are dropped.
- `JoinHandle::abort`. Explicitly cancel a task.
- `tokio::time::timeout`. When timeout is reached and the future awaits, it's cancelled.

Tokio documentation about cancellation safety: [1](https://docs.rs/tokio/latest/tokio/macro.select.html#cancellation-safety), [2](https://tokio.rs/tokio/tutorial/select#cancellation)

Using `tokio::spawn(future).await` rather than `future.await` prevents propagation of both cancellation and panic.

### How to ensure recovery runs

It's often that, to do some operation, the invariant has to be temporarily violated, then in the end recover the invariant. Pseudocode:

```rust
async fn do_something(...) {
    temporarily_break_invariant();
    some_operation().await;
    recover_invariant();
}
```

When the future get cancelled during the `some_operation().await`, the code of recovering invariant is not run, then invariant will be kept broken.

One way is to use [`DropGuard`](https://doc.rust-lang.org/std/mem/struct.DropGuard.html) to recover the invariant. Pseudocode:

```rust
async fn do_something(...) {
    temporarily_break_invariant();
    let _guard = DropGuard::new((), |()| {
        recover_invariant();
    });
    some_operation().await;
}
```

Then it will recover invariant under cancellation. And it also protects invariant in face of panic.

Also, what if recovering the invariant is async? Currently Rust has unstable async drop feature, but it's not yet complete (can be bypassed in non-async environments).

Another solution is to spawn a new task to prevent the propagation of cancellation. This method can work when recovery is async:

```rust
use futures::FutureExt; // for extension method `panic_unwind`

/// Note: it's the caller's responsibility to ensure it's not cancelled!
async fn do_something_inner(...) {
    temporarily_break_invariant();
    let _ = some_operation().catch_unwind().await;
    recover_invariant().await; // recovery can be async
}

/// This can be cancelled. But the `do_something_inner` cannot be cancelled.
async fn do_something(...) {
    let _ = tokio::spawn(do_something_inner(...)).await;
    ...
}
// error handling code omitted for brevity
```

Wrapping it into a new task prevents cancellation propagating from outside to inside. And don't call `JoinHandle::abort()` to the task handle. Then the future of `do_something_inner` cannot be cancelled. And the recover operation can be async. Also use [`futures::FutureExt::catch_unwind`](https://docs.rs/futures/latest/futures/future/trait.FutureExt.html#method.catch_unwind) to catch panic to ensure recovery still runs under panic.

Also note that unwanted concurrency may also break the invariant, so the previous may need to be used with async lock.

### Logging cancellation

Cancelling does not log by default. One way to make it log is to use [`DropGuard`](https://doc.rust-lang.org/std/mem/struct.DropGuard.html), and use `DropGuard::dismiss` in normal exit path:

```rust
async fn some_work() {
    let guard = DropGuard::new((), |()| println!("Early-cancelled!"));

    println!("Begin");
    tokio::time::sleep(Duration::from_secs(2)).await;
    println!("End");

    DropGuard::dismiss(guard); // important, do this in normal exit path
}

#[tokio::main]
async fn main() {
    let _ = timeout(Duration::from_secs(1), some_work()).await;
}
```

Note that if the function returns `Result` and uses `?`, the drop guard will also fire in non-cancel error case. And drop guard also fires on panic unwind. Solution is to have a future wrapper to log on cancellation. Example:

```rust
// It's a wrapper of future to print log when cancellation happens.
async fn log_on_cancel<F: Future>(future: F) -> F::Output {
    let guard = DropGuard::new((), |()| {
        if !thread::panicking() {
            println!("Early-cancelled!")
        }
    });
    let r = future.await;
    DropGuard::dismiss(guard);
    r
}

#[tokio::main]
async fn main() {
    let _ = timeout(Duration::from_secs(1), log_on_cancel(some_work())).await;
}

async fn some_work() -> anyhow::Result<()> {
    println!("Begin");
    maybe_error()?;
    tokio::time::sleep(Duration::from_secs(2)).await;
    println!("End");
    Ok(())
}

fn maybe_error() -> anyhow::Result<()> {
    if rand::random_bool(0.5) { Ok(()) } else { bail!("some error") }
}
```

### Sending data into channel

When cancellation is involved, it may not run the code of sending into channel, thus the data may be lost. It's recommended send data into channel early. If sending is too late, it may be cancelled before sending.

Another trap is using bounded channel `sender.send(...)` within `select!`. The [doc](https://docs.rs/tokio/latest/tokio/sync/mpsc/struct.Sender.html#method.send) says to firstly `reserve` to get a `Permit` (empty slot in bounded channel), then send using the permit. It's not necessary in unbounded channel.

Apart from sending into channel, other operations like filling cache should be done earlier, earlier than potential cancellation points. [Alan tries to cache requests, which doesn't always happen](https://rust-lang.github.io/wg-async/vision/submitted_stories/status_quo/alan_builds_a_cache.html)

### How cancellation interacts with io_uring

Cancellation also causes problems with io_uring.

- In epoll, the OS notifies app that an IO can be done, then the app does another system call to do IO. It involves context switching from kernel to app (receive notification), then to kernel (do the IO syscall) then to app (finishing IO).
  - The app can choose to not do the IO after receiving notification. This works well with Rust future cancellation.
- In io_uring, the OS directly finish IO (write to buffer) then tell the app. It's just a context switch from kernel to app (it's faster than epoll's kernel-to-app-to-kernel-to-app).
  - The app cannot choose to "receive notification but not do IO". When app receives notification, the IO has already been done by kernel.

The [`futures::io::AsyncRead`](https://docs.rs/futures/latest/futures/io/trait.AsyncRead.html) works on read operations that write into caller-owned buffer:

```rust
pub trait AsyncRead {
    fn poll_read(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>,
        buf: &mut [u8], // Note: caller passes mutable borrow of buffer
    ) -> Poll<Result<usize, Error>>;
    ...
}
```

When the buffer is owned by caller, the buffer will be dropped when caller future cancels. Cancelling Rust future doesn't necessarily immediately cancel the io_uring operation, so the kernel may write into the freed buffer. This is not memory-safe.

One workaround is to allocate an extra internal buffer for io_uring, then copy that buffer to caller's buffer after IO completes, but this workaround costs performance. 

That workaround can be avoided when the io_uring operations owns the buffer. Example: In [`monoio::io::AsyncReadRent`](https://docs.rs/monoio/0.2.4/monoio/io/trait.AsyncReadRent.html), the caller transfer ownership of buffer to it. When IO finishes, it transfers buffer ownership back:

```rust
pub trait AsyncReadRent {
    fn read<T: IoBufMut>(
        &mut self,
        buf: T, // Note: caller transfers buffer ownership
    ) -> impl Future<Output = BufResult<usize, T>>;
    ...
}
```

Having to pass buffer ownership doesn't mean each small buffer have to separate heap allocations. There is [`BytesMut`](https://docs.rs/bytes/latest/bytes/struct.BytesMut.html) that splits a shared buffer internally to reduce allocator overhead.

See also: [Notes on io-uring](https://without.boats/blog/io-uring/)

### Cancellation race conditions

As previously mentioned, if you do want cancellation, then Rust async cancellation is convenient. Every await point can cancel. No need to manually select on cancel signal everywhere.

However, cancellation is still full of race conditions. The task may finish right after "deciding" to cancel it but before calling `JoinHandle::abort`. Or right after calling `JoinHandle::abort`, the async task finishes despite being cancelled.

## Un-`poll`-ed futures

As previously mentioned, dropping a future cancels it. There is another kind of "cancellation": just not `poll` the future, without dropping the future.

It's also dangerous. It may cause deadlock or weird delaying.

### Futurelock

In `tokio::select!` you can pass ownership of a future, but you can also pass a future borrow. When a future borrow is passed, the future could become un-`poll`-ed future. When the un-`poll`-ed future holds lock it will deadlock. This is called [futurelock](https://rfd.shared.oxide.computer/rfd/0609).

Here is an example of futurelock:

```rust
use std::sync::Arc;
use std::time::Duration;
use tokio::sync::Mutex;
use tokio::time::sleep;
use futures::FutureExt;

#[tokio::main]
async fn main() {
    let lock = Arc::new(Mutex::new(()));

    tokio::spawn(simulate_contention(lock.clone()));

    // let `simulate_contention` take lock
    sleep(Duration::from_millis(100)).await;

    let mut xxx_future = do_xxx(lock.clone()).boxed();

    tokio::select! {
        _ = &mut xxx_future => { // Note: it passes future borrow to select
            println!("first branch has been run");
        }
        _ = sleep(Duration::from_millis(500)) => {
            println!("second branch has been run");
            do_yyy(lock.clone()).await;
        }
    };
}

async fn do_xxx(lock: Arc<Mutex<()>>) {
    println!("xxx started");
    let _guard = lock.lock().await;
    // ...
    println!("xxx done");
}

async fn do_yyy(lock: Arc<Mutex<()>>) {
    println!("yyy started");
    let _guard = lock.lock().await;
    // ...
    println!("yyy done");
}

async fn simulate_contention(lock: Arc<Mutex<()>>) {
    let _guard = lock.lock().await;
    sleep(Duration::from_secs(5)).await;
    println!("simulate contention done");
}
```

It outputs this then deadlock

```
xxx started
second branch has been run
yyy started
simulate contention done
```

In [`tokio::select!`](https://docs.rs/tokio/latest/tokio/macro.select.html), for each branch, you can pass a future ownership, you can also pass a borrowed future. 

`tokio::select!` will keep `poll`-ing the futures of each branch, until one future finishes [^select_else]. When finishing, `tokio::select!` will drop (cancel) the futures of all branches, as mentioned previously. However, if you pass a future borrow, it will only drop the borrow, but the borrowed future will not be dropped when `tokio::select!` finishes. The borrowed future `xxx_future` then becomes alive but un-`poll`-ed.

Note that `tokio::select!` can run the futures of all branches concurrently, but only one branch's result will be selected.

[^select_else]: If there is an `else` branch, then the `else` branch will be taken if all other futures are not ready, then `tokio::select!` finishes.

In that example, the un-`poll`-ed future (`xxx_future`) holds lock. Its held lock will only release in two cases: 1. the future is polled and progresses, 2. the future is dropped. But that future is not `poll`-ed and also not dropped, thus lock cannot release.

### Buffered stream issue

When using buffered stream, some futures in buffer may be temporarily un-`poll`-ed. This can cause weird delaying or deadlock.

See also:

- [Barbara battles buffered streams](https://rust-lang.github.io/wg-async/vision/submitted_stories/status_quo/barbara_battles_buffered_streams.html)
- [`for await` and the battle of buffered streams](https://tmandry.gitlab.io/blog/posts/for-await-buffered-streams/)
- [poll_progress](https://without.boats/blog/poll-progress/)
- [Never snooze a future](https://jacko.io/snooze.html)

## `select!` alternatives

As previously mentioned, `select!` involves risk of cancellation safety and futurelock. Using `select!` correctly is not easy.

One use case of `select!` is timeout. For timeout, `tokio::time::timeout` is a simpler alternative. It still has cancellation but it avoids futurelock.

Another use case of `select!` is to merge two data streams. For this case, just [`merge`](https://docs.rs/tokio-stream/latest/tokio_stream/trait.StreamExt.html#method.merge) is more straightforward than using `select!`. If using stream is awkward (source is not stream, hard to adapt), then just launch two async tasks, respectively take data from two sources and produce to same channel. In some places it's called "fan-in".

## Stack overflow caused by large future

Rust currently have no in-place initialization. Heap-allocating one thing requires firstly creating it on stack then move it to heap. In release mode, it can be optimized to directly initializing on heap. But in debug mode it still involves creating on stack.

Some futures may be very large. Creating a large future on stack can cause stack overflow.

Sometimes it stack overflows in debug mode but not release mode, because in release mode it directly writes to heap.

In Windows the default stack size is smaller so it's more likely to stackoverflow.

There is currently some inefficiency in future size. See [Async Future Memory Optimisation](https://github.com/rust-lang/rust-project-goals/blob/main/src/2026/async-future-memory-optimisation.md)
How to reduce future size:

- Avoid creating an in-place buffer like `let buf: [u8; 1024]`. The buffer will directly be in the future.
- When calling another async function, firstly box that future then await on it. If not boxed, the sub-future will be directly put inside parent future.
- Avoid having large arguments to async functions. If an async function accepts a future, try to make it accept boxed future argument.

See also [Async fn doubles argument size](https://github.com/rust-lang/rust/issues/62958)

## No implicit parallelism

The async is about "waiting multiple things at same time", but by default not "run your code". The IO tasks can run in parallel but your Rust code by default isn't executed in parallel. The `tokio::spawn` enables parallelism.

For example, the async stream by default give no parallelism:

```rust
#[tokio::main]  
async fn main() {  
    let mut result: Vec<_> = futures::stream::iter(1..=65535)  
        .map(|port| {  
            let host_port = format!("127.0.0.1:{port}");  
            async move {  
                println!("Testing port: {} {:?}", port, thread::current().id());  
                if let Ok(Ok(_)) =  
                    tokio::time::timeout(Duration::from_millis(200), TcpStream::connect(host_port))  
                        .await  
                {  
                    Some(port)  
                } else {  
                    None  
                }  
            }  
        })  
        .buffer_unordered(999999999)  
        .filter_map(|port| async move { port })  
        .collect()  
        .await;  
}
```

It will print 

```
Testing port: 1 ThreadId(1)
Testing port: 2 ThreadId(1)
Testing port: 3 ThreadId(1)
Testing port: 4 ThreadId(1)
...
```

## Thread-per-core async runtimes

Tokio uses work stealing. One async task submitted in one thread can run in another thread, so `tokio::spawn` requires future to be `Send`. There are thread-per-core async runtimes (e.g. [monoio](https://github.com/bytedance/monoio), [glommio](https://github.com/DataDog/glommio), [compio](https://github.com/compio-rs/compio)). Thread-per-core async runtimes don't require `Send`. 

Thread-per-core runtimes often relies on the kernel to distribute work between threads evenly. Linux has a mechanism of distributing networking work by hash of local ip+local port+remote ip+remote port, [see also](https://lwn.net/Articles/542629/). If there are many different clients and all requests are processed quickly, then work can be distributed to threads evenly, and thread-per-core can be more efficient than work stealing. But if there are many long-running tasks correspond to same remote ip and remote port, it may be inefficient because tasks cannot run in parallel. But it can be workarounded by explicitly use channels to send subtasks to other threads.

## Unbound concurrency use up resources

This trap is not Rust-specific. When using thread pool, it often has thread count limit, which limits concurrency. But in async, there is no concurrency limit by default. This is good for high-performance web server. But too high concurrency can cause OOM.

Solution is to add a concurrency limit. For web server, requests above limit should directly return failure, then the async task quickly finishes and stop occupying memory. For graph-traversing programs like scraper, it should use things like semapphore to limit concurrency. 

Related: in Golang, too high concurrency in logging can also cause OOM:

> 1. The ephemeral port exhaustion led to error messages when attempting to call memcached.
> 2. Every memcached error resulted in a log line being written synchronously to disk.
> 3. A large number of goroutines blocked in synchronous system calls led to the Go runtime spawning many OS-level threads (I learned that OS-level threads are [called _M_ in Go parlance](https://go.dev/src/runtime/HACKING)).
> 4. This large number of OS-level threads put memory pressure on the app.
> 5. As a result, the data plane experienced stop-the-world GC pauses as well as OOM kills.
> 
> \- [Thoughts on the Bluesky public incident write-up](https://surfingcomplexity.blog/2026/04/12/thoughts-on-the-bluesky-public-incident-write-up/)

Normally goroutine scheduler thread count matches CPU core count. However the previously mentioned issue of blocking scheduler thread also applies in goroutine. Go runtime solves this issue by scanning periodically and spawn new OS thread if necessacy. In that extreme case, it spawns too many OS threads. An OS thread uses much more memory than a goroutine. Goroutine scheduler's OS thread count limit is 10000 by defaul ([see also](https://pkg.go.dev/runtime/debug#SetMaxThreads)). (Too many OS threads is not the sole reason of OOM, but it exacerbates the problem.)

In Tokio, the async file IOs internally use `spawn_blocking` (it doesn't use truly async system API to read/write file). Tokio's thread pool backing `spawn_blocking` limits 512 OS threads by default ([see also](https://docs.rs/tokio/latest/tokio/runtime/struct.Builder.html#method.max_blocking_threads)). This reduces memory usage caused by OS thread, but async tasks still use memory. To avoid OOM, there should be a rate limiter or similar things.

### Wrong way to use bounded channel

It's commonly told that "bounded channel gives back pressure, so it avoids OOM". But it's only half of the story. If handling new requests just produce the bounded channel, it will still **accumulate pending async tasks that occupies memory**. It will still have OOM risk.

The OOM-proof way is to immediately fail request when channel buffer is full. Or if propagating the error is hard, still use normal `sender.send().await`, but add a semaphore on outside, and immediately fail request when concurrent request count reaches limit. When request fails, the async task will quickly finish and free its memory.

(Side note: the [`ConcurrencyLimitLayer`](https://docs.rs/tower/latest/tower/limit/concurrency/struct.ConcurrencyLimitLayer.html) applies limit by making new requests wait, rather than failing new requests, so it can reduce OOM risk but is not fully OOM-proof.)

There are cases where failing request is unacceptable. Then you need to redesign the blocking Restful API to split it to two: one submits task, and one gets result. Then use on-disk message queues like Kafka.

## Async lock is not always correct

In Tokio, the std mutex cannot be held across await point (because std mutex guard is not `Send`). Then one tendency is to replace the std mutex with async lock, because async lock can be held across await point. 

However, carelessly using async lock may cause unnecessary waiting or deadlock. There is an alternative to holding mutex across await point: locking twice, one before await, one after await.

Original (pseudocode):

```rust
let guard = lock.lock().unwrap();
use_data_in_lock_1(guard.deref());
fetch_some_data().await;
use_data_in_lock_2(guard.deref()); // Error, cannot hold lock across await point
```

Replacing the lock may cause unnecessary waiting. Another place acquiring the lock needs to wait for `fetch_some_data`, which may be totallyn unnecessary. One solution is to replace it with two places of locking:

```rust
{
    let guard = lock.lock().unwrap();
    use_data_in_lock_1(guard.deref());
}

fetch_some_data().await;

{
    let guard = lock.lock().unwrap();
    re_check_invariants()?;
    use_data_in_lock_2(guard.deref());
}
```

It's less convenient because in the second time of locking, you need to check whether the related data is still the same as when locking at first time (the data may change between the two locking). The upside is that the lock is not held when running `fetch_some_data` so it can avoid some unnecessary waiting.

## See also

[A Design Space Exploration of Async/Await](https://cel.cs.brown.edu/blog/design-space-async-await/)

[Why async Rust?](https://without.boats/blog/why-async-rust/)

[Async Rust can be a pleasure to work with (without `Send + Sync + 'static`)](https://emschwartz.me/async-rust-can-be-a-pleasure-to-work-with-without-send-sync-static/)

[Making Async Rust Reliable - Tyler Mandry](https://tmandry.gitlab.io/blog/posts/making-async-reliable/) 

[FuturesUnordered and the order of futures](https://without.boats/blog/futures-unordered/) 



