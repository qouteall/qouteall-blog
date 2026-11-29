---
date: 2025-10-25
tags:
  - Programming
---

# Deadlock, Circular Reference and Halting

<!-- truncate -->

These concepts: deadlock, circular reference, memory leak and halting, are deeply connected.

## Deadlock

Deadlock can be understood via **resource allocation graph**. It has two kinds of nodes:

- The unit of execution: Threads, processes, green threads (goroutines), async tasks, etc. They are drawn as round node.
- Synchronization primitives: Locks, channels, etc. They are drawn as square nodes.

Its edges represent **dependency**. A point to B means A depends on B. Specifically it has two kinds of edges:

- The thread[^thread_process] already holds the lock. **The lock's release depends on the thread's progress**. Edge points from lock to a thread. It denotes that the thread already holds the lock. It's called assignment edge.
- A thread tries to acquire a lock. **The thread's progress depends on the release of lock**. Request edge. Edge points from thread to lock. It's called request edge.

[^thread_process]: In some OS books it's refered as "process". In this article, "thread" can generally mean all kinds of execution units, including: threads, OS processes, SQL transactions, green threads (goroutines), async tasks, etc.

Deadlock occurs when that graph forms a **cycle**.

A simple two-lock deadlock in Golang:

```go
func goroutineA(lock1 *sync.Mutex, lock2 *sync.Mutex) {
	lock1.Lock()
	defer lock1.Unlock()
	// ...
	lock2.Lock() // deadlock here
	defer lock2.Unlock()
}

func goroutineB(lock2 *sync.Mutex, lock1 *sync.Mutex) {
	lock2.Lock()
	defer lock2.Unlock()
	// ...
	lock1.Lock() // deadlock here
	defer lock1.Unlock()
}
```

Resource allocation graph in deadlock state:

![](circular/deadlock_classical.drawio.png)

(Note that a resource allocation graph only shows one possible execution status. It's not some "static property" of code itself.)

Golang's locks are not reentrant. Deadlock can happen with only one lock and one goroutine(thread). I call it self-deadlock:

```go
type SomeObject struct {
	lock *sync.Mutex
	// ...
}

func (o *SomeObject) DoSomething() {
	o.lock.Lock()
	defer o.lock.Unlock()
	// ...
	o.DoSomeOtherThing()
}

func (o *SomeObject) DoSomeOtherThing() {
	o.lock.Lock() // deadlock here
	defer o.lock.Unlock()
	// ...
}
```

![](circular/deadlock_one.drawio.png)

(Rust's locks are also non-reentrant. But Java `synchronized` and C# `lock` are reentrant: one thread can acquire same lock multiple times.)

**These examples are simplified. The real-world deadlocks are less obvious (hidden behind abstractions) and often only trigger in specific conditions.** Some deadlocks rarely trigger and are hard to debug.

Sometimes retrying can solve deadlock. Retrying may evade the specific condition that deadlock relies on. But retrying may cause livelock, explained below.

## Implicit self-deadlock

Some containers does internal non-reentrant locking, which may cause self-deadlock.

Rust's standard library doesn't have equivalent of Java `ConcurrentHashMap`. There is [`DashMap`](https://docs.rs/dashmap/latest/dashmap/struct.DashMap.html). The `DashMap` does sharded locking: the map content is sharded based on hash. Each shard has a lock.

Java `ConcurrentHashMap` uses per-bucked locking, which is similar to sharded locking. But there is an important differences:

- Java locking is re-entrant by default. One thread can acquire the same lock twice. Rust locking is non-rentrant. One thread trying to acquire the same lock twice will deadlock.
- In `ConcurrentHashMap`, just reading is lock-free. But in `DashMap`, borrowing element holds lock.

In `DashMap`, removing an element when borrowing it causes deadlock:

```rust
let map: DashMap<u32, u32> = DashMap::new();
map.insert(1, 2);

...

let elem = map.get(&1).unwrap();
map.remove(&1); // this deadlocks
```

The `elem` is an guard object that holds lock. It will release when `elem` is dropped. It will drop in the end of scope[^rust_nll]. To solve this specific case, `drop(elem)` before removing.

[^rust_nll]: Rust has NLL(non-lexical lifetime). When NLL is triggered, a local variable will drop after last use, earlier than the end of scope. But any type that explicitly implements `Drop` will not trigger NLL. The dashmap element guard type `dashmap::mapref::one::Ref` implements `Drop` (because it needs to do unlocking) so it doesn't trigger NLL.

Apart from removing, inserting could also deadlock in `DashMap` if the corresponding bucket is locked. 

There are some alternative concurrent maps that don't deadlock: [crossbeam_skiplist](https://docs.rs/crossbeam-skiplist/latest/crossbeam_skiplist/) (lock-free ordered map), [papaya](https://docs.rs/papaya/latest/papaya/) (uses lock, but doesn't deadlock), [leapfrog](https://docs.rs/leapfrog/latest/leapfrog/) (lock-free if key and value types are atomic) ...

## Lock-free deadlock

Deadlock can also happen when there is no explicit lock. I call it **lock-free deadlock** [^lockfree_deadlock]. (The naming is similar to "[serverless servers](https://vercel.com/blog/serverless-servers-node-js-with-in-function-concurrency)", "constant variables", "[unnamed namespaces](https://en.cppreference.com/w/cpp/language/namespace.html#Unnamed_namespaces)", and "[asynchronous synchronization](https://www.researchgate.net/figure/Asynchronous-synchronization-Top-line-after-the-synchronization-request-has-been-sent_fig2_371203452)".)

[^lockfree_deadlock]: The channels and other message passing methods may internally involve locking. Lock-free deadlock refers to the deadlock that happens without any explicit locking.

There are two kinds of channel waiting: 

- Consumer waits for producer. (Channel is not buffered, or buffer is empty)
- Producer waits for consumer. (Channel is not buffered, or buffer is full) 

The resource allocation graph can also be generalized for channels [^resource_allocation_graph_generalize]. The channels are also square nodes. The meaning of two kinds of edge is different in the two waiting cases:

[^resource_allocation_graph_generalize]: The resource allocation graph was originally designed for only locks. The "resource" means the thing protected by lock. The "assignment" means assinging resource to a thread(process). But after generalizing it to channels, the meaning of "resource" changes: for consumer, data in channel is resource. But for producer, empty slot in buffer or consumption is a "resource".

|                | Consumer waits for producer             | Producer waits for consumer                |
| -------------- | --------------------------------------- | ------------------------------------------ |
| Assignmet edge | Produce **will** produce to the channel | Consumer **will** consume from the channel |
| Request edge   | Consumer waits on the channel           | Producer waits on the channel              |

Note the "will". It's what the program will do in the future, not what the program has already done. The "will produce" or "will consume" depends on program semantic and cannot be easily tracked. (So it's hard to detect deadlocks that involve not only locks at runtime.)

A simple Golang program showing lock-free deadlock: 

```go
func goroutineA(aToB chan string, bToA chan string) {
	aToB <- "Hello from A" // deadlock here
	msg := <-bToA
}

func goroutineB(aToB chan string, bToA chan string) {
	bToA <- "Hello from B" // deadlock here
	msg := <-aToB
}
```

In Golang, channels are not buffered by default, then producer waits for consumer. If the two channels are not buffers, it will deadlock:

![](circular/lock_free_deadlock_1.drawio.png)

Producing into a channel that no one will consume, it will wait forever. But changing the channel to buffered channel `make(chan string, 1)` will make the producer to not wait for consumer as long as buffer is not full. That deadlock can be solved by making channels buffered.

Note that Golang channel buffer must have a constant size limit. There are packages for unbounded channel ([chanx](https://github.com/smallnest/chanx)). Note that if big bursts happen it may out-of-memory.

Different choices of channel buffer:

- Use fixed-size buffer. When channel is full, producer blocks, this gives back pressure to producer. But if the pending requests accumulate, there will be more and more goroutines, then it still has OOM risk, unless there are other mechanisms (e.g. fail request if channel buffer is full).
- Use unbounded buffer:
  - If buffer is in-memory, it can **out-of-memory if big burst occurs**.
  - Use disk-backed event queue, such as Kafka. Disk can hold more data than memory, but it's still finite. Kafka discards messages according to retention policy. If disk space is used up, there may be other issues (e.g. database may fail to write).

A simple one-goroutine lock-free deadlock:

```go
ctx, cancel := context.WithCancel(context.Background())
defer cancel()
// ...
<-ctx.Done() 
```

### Buffered channels can still deadlock

The previous deadlock can be solved by making channel buffered. However, buffering doesn't solve all lock-free deadlocks. 

Simple example:

```go
func goroutineA(aToB chan string, bToA chan string) {
	msg := <-bToA // deadlock here
	aToB <- "Hello from A"
}

func goroutineB(aToB chan string, bToA chan string) {
	msg := <-aToB // deadlock here
	bToA <- "Hello from B"
}
```

Also, if buffer is fixed-sized, when buffer is full, it may still deadlock. Example

```go
results := make(chan int, 100)
var wg sync.WaitGroup
wg.Add(1)
go func() {
    defer wg.Done()
    for i := 0; i < 200; i++ {
        results <- i
    }
}()
wg.Wait()
// consume from channel here
```

### Pipe buffer full deadlock

If a parent process launches a child process and pipes child's stdin and stdout, then:

- If the stdin pipe buffer is full, parent will block when writing to child stdin, until child reads from it.
- If the stdout pipe buffer is full, child will block when writing to its stdout, until parent reads from it.

It may deadlock. Example:

(`cat` when invoked without any argument will read data from stdin and output same data to stdout. The example launches a subprocess `cat` then write large data to its stdin before reading from its stdout.)

```go
cmd := exec.Command("cat")

stdin, err := cmd.StdinPipe()
if err != nil { panic(err) }
defer stdin.Close()

stdout, err := cmd.StdoutPipe()
if err != nil { panic(err) }

err = cmd.Start()
if err != nil { panic(err) }

largeData := []byte(strings.Repeat("X", 233333)) // larger than pipe buffer

_, err = stdin.Write(largeData) // deadlock here
if err != nil { panic(err) }

// read from stdout after writing large data
buf := make([]byte, len(largeData))
stdout.Read(buf)
```

The reading and writing to subprocess should use different goroutine.

## Channel+Lock deadlock

Someone may want to simply fix data race by doing everythinng under lock. However, doing channel operation under lock can create deadlocks.

Example:

```go
func goroutineA(m *sync.Mutex, c chan string) {
    m.Lock()
    defer m.Unlock()
    value := <-c // deadlock here (assume goroutineA runs first)
}

func goroutineB(m *sync.Mutex, c chan string) {
    m.Lock() // deadlock here (assume goroutineA runs first)
    defer m.Unlock()
    c <- "some result"
}
```

![](circular/deadlock_channel_lock.png)

The recommended solution is to not produce/consume from channel when locking. Or fully get rid of shared mutable data, so locking is not needed.

## Unbuffered channel + consumer exit cause leak

For example, there is an unbuffered channel, and a poducer, and a consumer. The consumer exits. Then producer waits when producing. Leaks goroutine. This is an example from Go blog [Goroutine Leak Profiles](https://go.dev/blog/goroutine-leak-profiles)

```go
type result struct {
    res workResult
    err error
}

func processWorkItems(ws []workItem) ([]workResult, error) {
    // Process work items in parallel, aggregating results in ch.
    ch := make(chan result)
    for _, w := range ws {
        go func() {
            res, err := processWorkItem(w)
            ch <- result{res, err}
        }()
    }

    // Collect the results from ch, or return an error if one is found.
    var results []workResult
    for range len(ws) {
        r := <-ch
        if r.err != nil {
            // This early return may cause goroutine leaks.
            return nil, r.err
        }
        results = append(results, r.res)
    }
    return results, nil
}
```

Another example: do some work with timeout, using channel and select:

```go
func doWorkWithTimeout(timeout time.Duration) (string, error) {
	ch := make(chan string) // unbuffered channel
	go func() {
		result := doWork()
		ch <- result // this blocks
	}()
	select {
	case result := <- ch:
		return result, nil
	case <- time.After(timeout):
		return "", errors.New("timeout") // if this path is taken, ch will never be consumed
	}
}
```

`select` will finish if either case gives a result. If it timeouts, `select` will finish by second case and never consume from `ch`. So the `ch <- result` will hang forever, causing goroutine leak. This can be fixed by making `ch` buffered.

(Select also has traps in async Rust, but in a different mechanism (cancellation).)

One solution is to make the channel buffered. But it still leaks when buffer is full. You either ensure that the amount of data never reach buffer capacity, or use other signals (e.g. context) to make consumer tell producer to exit. Or simply make consumer never early-exit.

Strictly speaking, goroutine leak is not deadlock, but it's very similar to deadlock. Many memory leaks in Golang are caused by goroutine leak.

Both examples only trigger problem on error (exceptional) case. Testing in normal case doesn't reveal the problem.

Rust has an advantage. Rust channels are immune to missing-consumer halt. Rust's channels are separated to sender (tx) and receiver (rx). When there is no receiver, sending tiggers error. When there is no producer, consumer errors when buffer is empty. So the Rust equivalent of previous 2 examples don't cause thread leak / async task leak. (Golang uses GC so it cannot track whether there is consumer deterministically.)

## Priority inversion

In some real-time (or near-real-time) systems, important threads have higher priority than other thread. The thread scheduler tries to run higher-priority threads first. 

Priority inversion problem can make high-priority threads keep stucking, effectively similar to deadlock (although it's not deadlock).

The common priority inversion problem involves 3 threads, with low/medium/high priorities respectively:

- The low-priority thread holds a lock.
- A high-priority thread tries to acquire lock. It cannot and wait for low-priority thread to release lock.
- Another medium-priority thread keeps running. When medium-priority thread runs, it occupies CPU cores so that low-priority thread cannot run. The high-priority thread's running now indirectly depend on medium-priority thread. If medium-priority thread keeps running, high-priority thread will never run.


## SQL deadlock

There are explicit locks (updates, deletes, `select ... for update`, etc.). There are also implicit lockings. Here I will focus on non-obvious deadlocks related to implicit locking.

### MySQL foreign key deadlock

In MySQL (InnoDB), it implicitly locks foreign-key-referenced row to ensure foreign key validity. But this may cause deadlock. Example:

```sql
create table parent (
    id int primary key,
    update_time datetime(3)
) engine=innodb;

create table child (
    id int primary key,
    parent_id int,
    constraint fk_parent foreign key (parent_id) references parent(id)
) engine=innodb;

insert into parent(id, update_time) values (2333, now());
```

Then there are two concurrent transctions. Each transaction inserts a child then updates parent `update_time`:

| Transaction A                                                                  | Tranaction B                                                                             |
| ------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------- |
| `insert into child(id, parent_id) values (1, 2333);`                           |                                                                                          |
| Implicitly read-lock parent row                                                |                                                                                          |
|                                                                                | `insert into child(id, parent_id) values (2, 2333);`                                     |
|                                                                                | Implicitly read-lock parent row                                                          |
| `update parent set update_time = now(3) where id = 2333;`                      |                                                                                          |
| Write-locks parent row. Because it's read-locked by transaction B, wait for B. |                                                                                          |
|                                                                                | `update parent set update_time = now(3) where id = 2333;`                                |
|                                                                                | Write-locks parent row. Because it's read-locked by transaction A, wait for A. Deadlock. |

That deadlock is caused by **locking more than what it needs to lock** (locking is too coarse-grained). To ensure the foreign key validity, it only need to ensure parent row don't get deleted (or change primary key). It doesn't need to lock whole parent row.

That deadlock can be prevented by changing timestamp before inserting child. It avoids upgrading read lock to write lock.

In PostgreSQL, when touching child row, it does fine-grained `for key share` locking to parent row. `for key share` doesn't prevent changing parent field other than referenced key. That deadlock case won't happen in PostgreSQL.

But in PostgreSQL foreign key can still deadlock with `for update`. `for update` is exclusive to `for key share`. Two transactions can firstly `for key share` lock the same parent row then `for update` the parent row then deadlock. It can be solved by replacing `for update` with `for no key update` which doesn't overlap with parent fields used by foreign key.

### MySQL gap lock deadlock

Normally, a row that does not yet exist cannot be locked. But MySQL can "lock a row that does not yet exist", by locking on a gap in index. It's called gap lock. It's used in repeatable read level. [^predicate_lock]

[^predicate_lock]: Apart from gap lock, there is another way of locking a row that doesn't yet exist: predicate lock. It prevents all new values that follow a predicate. It's used by PostgreSQL in serializable level.

Gap lock can cause deadlock.

For example, I have a table of users. The users with `status=1` cannot duplicate name. But users with other statuses can duplicate name. This conditional uniqueness cannot be enforced by a simple unique index in MySQL[^unique_index]. So the application enforces it in backend code.

[^unique_index]: Actually the conditional uniqueness can be enforced in MySQL using unique index, by adding a new user id field that's only not null when status is 1. MySQL unique index allows duplicating null. But the enforce-uniqueness-by-backend-code pattern is still commonly used.

```sql
create table users (
    id int auto_increment primary key,
    name varchar(50),
    status int, -- users with status 1 cannot duplicate in name
    index name_index (name)
) engine=innodb character set utf8mb4 collate utf8mb4_bin;
```

| Transaction A                                                                   | Transaction B                                                                              |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| `select id from users where name = 'xxx' and status = 1 for update;`            |                                                                                            |
| Implicitly do read-gap-lock on `name_index`                                     |                                                                                            |
|                                                                                 | `select id from users where name = 'xxx' and status = 1 for update;`                       |
|                                                                                 | Also implicitly do read-gap-lock on `name_index`.                                          |
| `insert into users(name,status) values ('xxx', 1);`                             |                                                                                            |
| Try to do write-gap-lock. The same gap is already read-locked by B. Wait for B. |                                                                                            |
|                                                                                 | `insert into users(name,status) values ('xxx', 1);`                                        |
|                                                                                 | Try to do write-gap-lock. The same gap is already write-locked by A. Wait for A. Deadlock. |

PostgreSQL doesn't have gap lock and won't deadlock in that case. However, PostgreSQL cannot prevent name duplication in that setup (repeatable read level, `select ... for update`). MySQL gap lock can ensure no duplicaiton in that setup. In PostgreSQL, if you want to ensure conditional uniqueness, it's recommended to use [partial unique index](https://www.postgresql.org/docs/current/indexes-partial.html).

### Common cause: upgrading read lock to write lock

In the previous two deadlocks, the common thing is that it directly upgrades read lock to write lock.

When two transactions (threads) both acquire same read lock, then when they both want to upgrade read lock to write lock, it deadlocks. 

Upgrading read lock to write lock is prone to deadlock. So most in-memory read-write-lock implementations (Golang `RWMutex`, Java `ReentrantReadWriteLock`, Rust `RwLock`, etc.) don't support directly upgrading read lock to write lock. Trying to write lock when holding read lock will directly deadlock (determined deadlock, not conditional).

The in-database deadlocks can be mostly solved by enabling deadlock detection and doing transaction retry.

But the in-memory deadlocks cannot be simply solved by that. Programming languages doesn't do rollback for you. Deadlock detection has limitations (Golang deadlock detection only trigger if all goroutines block). In-memory deadlocks need to be carefully prevented.

## Livelock

Livelock means keep retrying but keeps failing. One kind of livelock can be triggered by circuit breaker and inter-service circular dependency.

Circuit breaker: when a service starts failing requests, the circuit breaker thinks the service is overloaded, then all new requests are intercepted and fail. Then after some time it allows some requests to pass through. If these requests succeeded, circuit breaker thinks the service recovers then stops intercepting requests, returning to normal.

There are cases where two services depend on each other (service A calls service B, then service B calls another API of service A). Their initialization has no circular dependency so the circular dependency can form without problem, until circuit breaker is triggered. When A's circuit breaker intercepts requests, B's requests to A will fail, then B's requests fail, B's circuit breaker starts intercepting requests to B.

When circuit breaker tries to recover by allow a portion of requests, the allowed requests still likely fail because there is circular dependency and both services are shielded in circuit breaker. This creates livelock. Both services keep retrying without succeed.


## Rust async deadlock

### Blocking executor thread

Using non-async mutex (and other non-async blocking) will block the async runtime's scheduler thread. Async runtime is cooperative, which cannot use the thread to run other async tasks. It make previously unrelated task contend on finite scheduler thread resources.

See: [How to deadlock Tokio application in Rust with just a single mutex](https://turso.tech/blog/how-to-deadlock-tokio-application-in-rust-with-just-a-single-mutex)

### Futurelock

It's caused by having a future that's holding lock, and the future is abandoned (will never be polled), but the future is not dropped. That future will never run and the lock will never release.

It's different to normal cancellation, where the future is dropped when cancelled.

See: [Futurelock](https://rfd.shared.oxide.computer/rfd/0609), [my explanation](./../2026/Rust%20async%20traps#futurelock)

## Circular reference counting leak

Reference counting leaks memory if there exists a cycle of strong references.

- **Reference counting works locally**. It only tracks how many references point to one object. It only triggers when references to one object adds/removes.
- **Tracing GC works globally**. It knows all GC roots and scans the whole object graph.
- **Cycle is a global property**. If the cycle can be arbitrarily large, no local-only mechanism can detect a cycle. However if you limit the cycle size (e.g. at most 3-node cycle) then it's a local property and can be detected by local mechanisms.

The common solution is to use weak reference counting to cut cycle, as developers know the reference structure and know where cycles can form.

### Memory leak even when having GC

Tracing GC can handle the unreachable cycle. However it's still possible to leak memory in GC, by keeping the unused data reachable from GC roots. Examples:

- Keep adding things into a container and never remove (e.g. in Java forget to override `equals` and `hashcode`).
- Registers a global callback. Forget to unregister callback when it's no longer useful. All data captured by callback will not be collected.
- There is a large tree structure. Every child in tree references parent (circular reference). When you only need one node of tree, the whole tree is kept reachable.
- Golang allows interior pointer. Having an interior pointer keeps the whole object alive. Keeping a small slice within a large slice can leak memory.
- Leaked threads/goroutines leaks memory. They are GC roots.

These memory leaks are often related to containers and lambda capture.

With GC it's still possible to leak resources not controlled by GC, like file handles, TCP connections, memory manged by native code, etc.

Note that the threads (goroutines, async tasks, etc.) contains GC roots. Deadlock or thread leak causes memory leak under GC.

Rice's theorem tells that it's impossible to reliably tell whether program will use a piece of data (unless in trivial case). If an object is unreachable from GC roots, then it obviously won't be used. But if some data won't be used, it may be still referenced. This is the case that tracing GC cannot handle.

Also, in JavaScript, a closure keeps the whole "enviornment" alive. A closure can keep alive the things that it doesn't capture. This creates more chances of memory leak than other GC languages:

#### JS memory leak due to closure capturing more than necessary

In JS, the closure captures the whole environment, not just the used variables. For this example:

```js
function heavyTask() {
  const massiveData = new Array(1000000);

  return () => {
    console.log("Task executed");
  }; // this closure keeps strong reference to massiveData
}

const runTask = heavyTask();
// if runTask is reachable, the massiveData won't be collected by GC
```

Although the closure doesn't use `massiveData`, the JS engine still make the closure strong-reference the `massiveData`. This may cause unintentional memory leaks.

One related post by Jarred Sumner ([Link](https://x.com/jarredsumner/status/2017825694731145388)):

> Here's a 1 GB memory reduction for very long Claude Code sessions
> 
> Before: `() => controller.abort()`
> Fix: `controller.abort.bind(controller)`
> 
> ```
> // Avoid creating a closure over `this`, `init`, or `options` to prevent memory leaks.
> // An arrow function like `() => controller.abort()` captures the surrounding scope,
> // which includes the request body and other large objects. When the user passes a
> // long-lived AbortSignal, the listener prevents those objects from being GC'd for
> // the lifetime of the signal. Using `.bind()` only retains a reference to the
> // controller itself.
> ```

([Related](https://x.com/robpalmer2/status/2017877412608987362))

The same memory leak doesn't exist in other languges including Python, Java, C#, etc. It's JS-specific.

Then why does JS engine do that? The JS engine can definitely analyze the source code of closure to see that it doesn't capture a variable in environment. However there is `eval` that can use the environment's variable without explicitly mentioning it. Example:

```js
function outer() {
  const massiveData = new Array(1000000).fill(0);

  return (source) => {
    return eval(source);
  };
}

const closure = outer();

console.log(closure("massiveData.length"));
```

It prints `1000000`. The closure uses the `massiveData` without explicitly mentioning `massiveData`.

But technically the JS engine can check whether function body AST contains `eval` call then do special treatment[^indirect_eval]. So there is no language feature that fundamentally prevent JS engines from doing that memory leak fix. It's just a problem of current implementations. Maybe future versions of JS engines will fix that.

[^indirect_eval]: What if the `eval` function reference is put to some global variable, then the closure can use `eval` without explicitly mentioning `eval`? In JS the `eval` is not a simple function. It `eval` is indirectly called without explicitly mentioning `eval` it will use global scope as environment, so not directly mentioning `eval` in closure cannot dynamically access closure environment.

## Observer circular dependency

Observer pattern is common in GUI applications. It's a common pattern to use observer to make some data's update to propagate to other data. However, it may form a circular dependency, then stuck in dead recursion:

```go
type ObservedValue[T any] struct {
	Value T
	Observers []func(T)
}

func (o *ObservedValue[T]) AddObserver(observer func(T)) {
	o.Observers = append(o.Observers, observer)
}

func (o *ObservedValue[T]) SetValue(value T) {
	o.Value = value
	for _, observer := range o.Observers {
		observer(value)
	}
}

func main() {
	a := ObservedValue[int]{Value: 0}
	b := ObservedValue[int]{Value: 0}
	a.AddObserver(func(value int) {
		b.SetValue(value + 1)
	})
	b.AddObserver(func(value int) {
		a.SetValue(value + 1)
	})
	a.SetValue(1) // stuck in dead recursion
}
```

Similar thing can happen in React:

```js
function SomeComponent() {
    const [countA, setCountA] = useState(0);
    const [countB, setCountB] = useState(0);

    useEffect(() => {
        setCountB(countA + 1);
    }, [countA]);

    useEffect(() => {
        setCountA(countB + 1);
    }, [countB]);
    
    ...
}
```

React effect triggers in next iteration of event loop so it won't directly dead recursion, but it will keep doing component re-render which costs performance.

## Ordering breaks cycle

If there is a partial ordering, and edge can only be formed follow the order, then cycle cannot exist.

Although cycle is a global property, **ordering is a local property that can trasitively propagate to global** ($a < b \land b < c \Rightarrow a < c$).

If there is a globally uniform ordering of holding locks, then deadlock won't occur. For example, if there are two locks `lock1` and `lock2`, if I ensure that `lock1` must be already held when locking `lock2`, then there won't be the case that a thread acquired `lock2` is acquiring `lock1`. Then in resource allocation graph, the path from `lock2` to `lock1` cannot be formed. So deadlock can be prevented.

Note that (outside of SQL) "lock order" isn't simply the order of `lock()` operations. If you only hold at most one lock at the same time, then locking in whatever order won't deadlock. "Locking A before B" means must already hold A when trying to lock B. (In SQL there is no way to release lock within transaction. Locks are automatically released after transaction ends. So in SQL "lock order" correspond to order of locking.)

Rust favors tree-shaped ownership. There is a hierarchy between owner and owned values. This creates an order that prevents cycle. If you use sharing (reference counting) but don't use mutability, then creating new value can only use already-created value, so circular reference is still not possible. Only by combination of sharing and mutability can circular reference be created.

Without mutability or lazy evaluation, reference cycle cannot be created. Because new values can only contain the existing values when creating it (order of evaluation prevents cycle). With lazy evaluation, the not-yet-created values can be used so circular reference is possible.

[Structured concurrency](https://en.wikipedia.org/wiki/Structured_concurrency) makes waiting relation tree-shaped. The tree shape forbids cycle so structured concurrency (alone) is free of deadlock.

## Grouping can create cycle

![](./circular/grouping_cycle.drawio.png)



Grouping two locks into one lock can introduce new deadlock. It locks more than what you need to lock. One example is the MySQL foreign key deadlock.

But splitting lock can also introduce new deadlock.
![](./circular/deadlock_coarse.drawio.png)

## Preventing deadlock at compile time

### Ensuring locking order

Prevent deadlock of only locks can be done by ensuring locking order.

One way is to encode the locking status into type. For example, if you have 3 locks, A, B, C. You want to enforce consistent locking order. Then there will be these "token" types: `CanLockABC`, `CanLockBC`, `CanLockC`, `CanLockNothing`. The token type is linear. It cannot be cloned. Locking consumes a token and gives another token. Unlocking also consumes token and gives back token. Locking B requires token of type `CanLockABC` or `CanLockBC`, then gives `CanLockC`. This design enforces consistent locking order. But it requires many token passing. These token passing will interfere with app logic. If some locking logic is conditional to runtime data, then dependent type will probably be needed. It will get very hard to write.

Another way is to simply doesn't allow a thread to hold another lock when holding lock. If a thread wants to hold two locks, it needs to hold two locks together in one time.

[Related](https://medium.com/@adetaylor/can-the-rust-type-system-prevent-deadlocks-9ae6e4123037), [Related](https://www.botahamec.dev/blog/how-happylock-works.html)

### Choreographic programming

[Choreographic programming](https://en.wikipedia.org/wiki/Choreographic_programming) is a programming paradigm, where one piece of code describes the logic of whole distributed system. It can prevent deadlock in message passing.

In procedural programming, the code receiving from channel and code sending to channel are two separate pieces of code. Different threads(processes) have independent control flow that can freely choose to receive or send in any condition, which can cause channel deadlock. 

But in choreographic programming, there is a unified control flow between different parties (e.g. client and server). Message passing between two sides is one atomic operation in the unified control flow (unlike in procedural programming, it's two operations, one in sender, one in receiver). The unified control flow ensures when one side is receiving, the other side must be sending, vice versa. So it's impossible to have deadlock.

## Runtime deadlock detection

SQL databases can reliably detect deadlock. In SQL, a transaction keeps acquiring locks and only release when transaction ends. There is no non-lock waiting. It's simple.

In normal programs, detecting deadlocks caused by only locks is easy. Because it can track what threads holds a lock. Then it knows a lock's release depends on which thread's progress. It only needs to track program's current behavior, and don't need to predict program's future behavior.

But for non-lock waiting, detecting deadlock is not that easy. If a thread waits on a channel to consume, you need to know which thread will produce to that channel. Sometimes a thread can reference a channel but won't produce to it. Knowing it accurately requires analyzing the program's behavior **in the future**. If the analysis is conservative, the deadlock detection will be unreliable. Analyzing accurately will encounter limitation of Rice's theorem (explained below).

## How free-threading Python handles container locking

Starting from Python 3.13, Python supports free threading, getting rid of global interpreter lock (GIL). But then the Python's container operations may cause data race, without the protection of GIL. 

So Python adds locks to every container. But naively adding locking on every container operation can cause deadlock that doesn't exist with GIL.

Python solves that issue using [Python critical sections](https://peps.python.org/pep-0703/#python-critical-sections):

- **One thread only holds one container lock at a time**. If the thread locks container A then try to do something on container B, it firstly release lock on A.
- When for looping on a container, it doesn't keep locking the container. It only brefly locks when accessing container.
- When a thread is suspended, it temporarily releases lock.
- It uses some lock-free operations to reduce locking. But locking is still used.

There are operations that involve two containers, like `list.extend(iterable)`. It can alternate between locking `list` and locking `iterable`, only locking one at once. This also means that the `list.extend(iterable)` operation won't be atomic. 

That locking is only for protecting internal data structure validity. That locking is within Python interpreter, different to explicit locking (e.g. `threading.Lock()`).

## Lazy evaluation circular reference

### Infinite container

Haskell is a pure functional language where there is no mutable state. Haskell also has lazy evaluation.

Haskell has lazy evaluation so it allows circular reference. Example:

```haskell
ones :: [Integer]
ones = 1 : ones
```

It will be an infinte list of `1`s.

It can also be seen as a tree structure expand infinitely, with no circular reference.

Similarily, this

```haskell
from :: Integer -> [Integer]
from n = n : from (n + 1)
```

creates an infinite list of increasing integers from `n`.

Although the conceptual list is infinitely large, due to lazy evaluation, only the needed places need to be computed and stored into memory. They can be used as long as computation don't use the whole list.

### Reverse state monad

In normal state monad, the new state is computed on old state. But in reverse state monad, the state flows backwards. Old state can be computed on new state. You can change the old state that's used in previous computation. This "magic" relies on lazy evaluation.

Definition of reverse state monad:

```haskell
newtype RState s a = RState { runRState :: s -> (a, s) }

instance Monad (RState s) where
  ...
  RState sf >>= f = RState $ \state2 ->
    let (oldResult, state0) = sf state1
        (newResult, state1) = runRState (f oldResult) state2
    in (newResult, state0)
```

It has circular dependency: `(oldResult, state0) = sf state1` uses `state1` obtained in next line. The next line uses `oldResult` obtained in previous line.

Example usage:

```haskell
{-# LANGUAGE GeneralizedNewtypeDeriving #-}

import Control.Monad (ap)

newtype RState s a = RState { runRState :: s -> (a, s) }

instance Functor (RState s) where
  fmap f st = RState $ \s ->
    let (a, s') = runRState st s
    in (f a, s')

instance Applicative (RState s) where
  pure x = RState $ \s -> (x, s)
  (<*>) = ap

instance Monad (RState s) where
  return = pure
  RState sf >>= f = RState $ \state2 ->
    let (oldResult, state0) = sf state1
        (newResult, state1) = runRState (f oldResult) state2
    in (newResult, state0)

get :: RState s s
get = RState $ \s -> (s, s)

put :: s -> RState s ()
put s = RState $ \_ -> ((), s)

-- it modifies old state based on new state
modify :: (s -> s) -> RState s ()
modify f = RState $ \s -> ((), f s)

example :: RState Int String
example = do
  x <- get
  modify (* 2)
  y <- get
  return $ "Before: " ++ show x ++ ", After: " ++ show y

main :: IO ()
main = do
  let result = runRState example 2333
  putStrLn $ show result
```

It will output

```
("Before: 4666, After: 2333",4666)
```

Note that reverse state monad is still in a normal Haskell program. It cannot magically "make time flow backwards". It also cannot magically solve equations to compute old state based on new state. If new state relies on old state it will just dead recursion.

### Limitations of Haskell lazy evaluation

Haskell lazy evaluation is tied to evaluation order. For `a || b`, it always try to evaluate `a` even if `b` is known to be true. Haskell lazy evaluation cannot be used for solving equations. (Prolog can be used for solving equations)

Lazy evaluation may also cause memory leak. For example, if you have a large list of integers and you compute sum of it. If the sum value is never used, the list will be still kept in memory for possible evaluation.

## Halting problem

[Halting problem](https://en.wikipedia.org/wiki/Halting_problem) is proved impossible to solve, by using circular reference.

Assume there exists a function `halts(program, input)`, which takes in a `program` and `input` data, and outputs a boolean telling whether `program(input)` will eventually halt.

Then construct a paradox program `paradox`: 

```pseudocode
fn paradox(program: Program) {
    if halts(program, program) {
        while true {} // dead loop
    } else {
        return; // halts
    }
}
```

Then `halts(paradox, paradox)` will cause a paradox. If it returns true, then `paradox(paradox)` halts, but in `paradox`'s definition it should deadloop.
  
[Rice's theorem](https://en.wikipedia.org/wiki/Rice%27s_theorem) is an extension to Halting problem: All non-trivial semantic properties of programs are undecidable (includes whether it eventually halts).

(Note that halting problem cares about whether program halts in finite time, but don't care about how long it takes. A program that need to run 1000 years to complete still halts.)

For a Turing machine, if the states are nodes, then each iteration of running is an edge, jumping from old state to new state. It forms a graph. Not halting is having a cycle in that graph, and that cycle is reachable from beginning state.

### Nothing can be analyzed?

Halting problem and Rice's theorem says that we cannot reliably analyze arbitrary Turing-complete programs. 

But it doesn't mean nothing can be analyzed. We can still do useful **conservative analysis**. There are many analyzable programs that we can prove that they definitely halts. There are some programs that we are not sure whether it halts, then conservative analysis treats them as non-halting. This is what Lean does.

It's similar to Bloom filter. If it doesn't hit bloom filter, the element is definitely missing. But if it hits, it may be present or missing.

Rust has a lot of constraints to limit sets of programs to an analyzable subset, so it can analyze about memory safety and thread safety. But Rust is still Turing-complete. [^rust_rice]

[^rust_rice]: Rust can ensure memory safety (when not using unsafe) and is still Turing-complete. This doesn't contradict with Rice's theorem. Because under Rust's constraint memory safety is a "trivial property". Memory safety property doesn't translate from or to halting property. 

## Non-Turing-Complete programming languages

SQL is not Turing-complete when not using recursive common table extension (`with recursive ...`) and other procedural extensions (e.g. `while`).

The proof languages describe both program and proof, according to [Curry–Howard correspondence](https://en.wikipedia.org/wiki/Curry%E2%80%93Howard_correspondence). The propositions, like `1 + 1 = 2`,  `x -> (x + 0 = x)`, correspond to types. Getting a value of a type is treated as proving the proposition corresponding to the type. It only works in pure functional programming where there is no side effect (e.g. IO, mutation) or randomness. It also requires the program to always halt given any valid input, because a program that deadloops cannot compute the output value.

The proof languages Lean is not Turning-complete. Because a valid proof require the corresponding program to halt. They have special mechanisms (halt checker) to ensure that program eventually halts. 

The existence halt checker doesn't violate halting problem because it's overly strict (may treat some halting program as non-halting).

Strictly speaking, Turing complete requires infinitely large memory, so all practical computers and languages don't satisfy strict Turing complete.

## Ethernet loop

In the raw form of Ethernet, switches don't communicate topology information to each other.

How raw form of Ethernet do routing:

- When it receive a packet from one interface, it knows that the source MAC address correspond to that interface. It's stored into MAC address table. This is self-learning.
- When it doesn't know which interface a MAC address correspond to, it broadcasts packet to all other interfaces, except for the interface that the packet comes from. 

It works fine when there is no cycle in network topology. But when there is a cycle, the broadcast will come back to the same switch but from another interface. It not only messes up the self-learning of MAC address table, but can also cause the switch to broadcast the same packet again, and again, causing boradcast storm. 

This is solved in spanning tree protocol, where switches share topology information with each other, then break the loop.

## Networking protocol circular dependency

- DNS over HTTPS (DoS). Normally HTTPS requires DNS to resolve domain name to IP address. But DoS requires using HTTPS. It's fine because HTTPS allows sending request using raw IP address, and certificates can work for raw IP address.
- BGP. BGP is used for communicating routing-related information, which is used in IP protocol. But BGP uses TCP, which depends on IP. This is fine because BGP's external commmunication only targets directly-connected neighbors.
- Network time security (NTS) protocol depends on TLS. But TLS verifies certificate using current time. If current time is outside of certificate valid range it cannot sync time. Can be workarounded by manually setting time to current time.

## Service overload feedback loop

One service A calls another service B. If B is nearly overloaded and process requests slowly, then A's requests timeout and retries, then B will be even more overloaded. This creates a feedback loop that turns nearly-overloaded to fully down.

(Most backend services don't implement early cancellation correctly, so closing TCP connection doesn't immeidately free resources of the request [^early_cancellation].)

[^early_cancellation]: It's hard to implement early cancellation. If the client closes TCP connection during request processing, the backend often don't immediately stop request processing code and free its memory immediately. Directly killing a thread is unsafe as it may cause cleanup (free resource, release mutex) to not run or violate an invariant of data structure.

Another factor: when service A's requests to service B hang for long time, A also accumulates waiting threads/coroutines. A will use more resources (memory, threads, coroutines, etc.) and may also overload or down.

Circuit breaker aims to solve that issue. It directly prevents request from being sent when target service is overloaded. (But circuit breaker can cause livelock when two services call each other.)

About out-of-memory: For GC applications, when memory is not enough, it often stucks in long GC pause instead of directly crashing. This cause the TCP connections of it to not close and the callers of that service to continue waiting until timeout. This issue doesn't exist for non-GC applications, as they tend to directly crash when memory is not enough.

About database and caching: in some systems, the database cannot handle all requests. The database can only handle requests if there is a cache (e.g. Redis) that handles 90% requests in front of database. After cache service restarts, the database overloads because too many requests hit database. Database can only run if cache fills, but cache cannot be filled because database overloads. Solution is to only allow a small set of requests in gateway and gradually increase the limitation. [Cache stampede](https://en.wikipedia.org/wiki/Cache_stampede).

This can also happen after reducing cache TTL (time to live). After reducing cache TTL, the database load may keep increasing. [Example on GitHub](https://github.blog/news-insights/company-news/addressing-githubs-recent-availability-issues-2/).

## Break-my-tool outage

An outage can break your tool for solving the outage:

> In order to make that fix, we needed to access the Kubernetes control plane – which we could not do due to the increased load to the Kubernetes API servers.
> 
> [API, ChatGPT & Sora Facing Issues - OpenAI Status](https://status.openai.com/incidents/ctrsv3lwd797)

> All of this happened very fast. And as our engineers worked to figure out what was happening and why, they faced two large obstacles: first, it was not possible to access our data centers through our normal means because their networks were down, and second, the total loss of DNS broke many of the internal tools we’d normally use to investigate and resolve outages like this. 
> 
> [More details about the October 4 outage - Engineering at Meta](https://engineering.fb.com/2021/10/05/networking-traffic/outage-details/)

> Many of our internal users and tools experienced similar errors, which added delays to our outage external communication.
> 
> [Google Cloud services are experiencing issues and we have an other update at 5:30 PDT](https://status.cloud.google.com/incidents/cFXPsFUnUELR8U2bQeGz)

About firewall rule:

- Changing firewall rule can block your SSH connection to the server, then you cannot remove the firewall rule via SSH.
- In Windows, the domain controller can deploy a firewall rule to subordinate PCs that blocks their connections to domain controller. Then the domain controller cannot revert the firewall rule to PCs.

## Old Python packaging circular dependency


> The problem was [setup.py](https://setuptools.pypa.io/). You couldn’t know a package’s dependencies without running its setup script. But you couldn’t run its setup script without installing its build dependencies. [PEP 518](https://peps.python.org/pep-0518/) in 2016 called this out explicitly: “You can’t execute a setup.py file without knowing its dependencies, but currently there is no standard way to know what those dependencies are in an automated fashion without executing the setup.py file.”
> 
> This chicken-and-egg problem forced pip to download packages, execute untrusted code, fail, install missing build tools, and try again. Every install was potentially a cascade of subprocess spawns and arbitrary code execution. Installing a source distribution was essentially `curl | bash` with extra steps.
> 
> \- [How uv got so fast](https://nesbitt.io/2025/12/26/how-uv-got-so-fast.html)

That issue was then addressed in new standards.

## Layouting circular dependency

Footnote oscillation problem: in book layouting, if a footnote mark is near bottom of page, the footnote content takes space and push the footnote mark into the next page, then the footnote content also need to move to next page, but then there is more free space in original page so the footnote mark moves back. One solution is to allow footnote content to be in next page. [Related](https://tex.stackexchange.com/questions/490416/allow-footnote-to-appear-on-next-page)

Self-fulfilling scrollbar: it's possible that scrollbar is needed when scrollbar is present, and scrollbar is not needed when scrollbar is not present. In desktop, scrollbar takes width[^scrollbar]. Reducing available width makes content higher.

[^scrollbar]: Except that in macOS scrollbar does not take space by default.

If the layout changes based on whether width reach a threshold, scrollbar may cause infinite flicker. For example, if its available width is larger than 900px then it's treated as desktop and shows large detailed info. But if its available width is smaller than 900px, it's treated as mobile and shows small summarized info. Near the threshold, it's possible that 1. in desktop view, content is too high, scrollbar appears and taks space 2. available width become lower than threshold due to scrollbar 3. become mobile view, content is not high enough and scrollbar disappears 4. available width above threshold, become desktop view 5. repeat. [One similar example](https://github.com/jbaysolutions/vue-grid-layout/issues/715).

### CSS layouting circular dependency

When there is no flexbox, grid or table, CSS uses "width flows top-down, height flows bottom-up"[^css_wdith_height] principle:

- Child `height: 50%` doesn't work if parent height depends on child height.
- The `padding-top: 20%` uses 20% of parent width, not parent height.

[^css_wdith_height]: When writing axis flips (e.g. `writing-mode: vertical-rl`) the principle changes to "height flows top-down, width flows bottom up".

When flexbox, grid and tables are involved, things become more complex. The browser may need to iterate on layout for many times to compute the layout.

## Multi-stage handling of cycle

There are cases that, then the data structure contains cycle, eager computation will stuck in dead recursion. In many cases, they can be solved by two-stage processing.

For example, to deep-clone a data structure that contains cycles, direct recursion copy will cause dead recursion. Solution is to make it two-stage: first stage copies the nodes, without eagerly copying edges and pointed nodes; second stage copies the edges and fixes the node references.

In C, writing two mutually-recursive functions requires separately declare the two functions eariler. Because C is designed that compiler can compile in one pass. Modern languages doesn't require separate declaration because modern compilers are multiple-stage (there is a stage for collecting all definitions, before name resolution).

Zig comptime evaluation is lazy. Two generic types can use each other without making compiler stuck in dead recursion. Just using a generic type doesn't necessarily trigger evaluation of type definition (unless the type's size/layout/other information is needed).

Note that when the algorithm requires non-local information propagation in graph, and the information only propagates through edges (not simple global broadcast), then a finite amount of stages is not enough. It requires a variable amount of stages to iteratively propagate the information across graph.

## Rust auto trait inference cycle

In Rust, whether a struct type satisfies `Send` trait depends on whether all fields of it satisfy `Send` trait. Then it can crate circular dependency. Classical example:

```rust
struct List<T> { data: T, next: Option<Box<List<T>>> }
```

Whether `Box<T>` and `Option<T>` is `Send` is same as whether `T` is `Send`. So it can be simplified to: `List<T>` is `Send` if and only if `T` is `Send` and `List<T>` is `Send`. If `T` is not `Send` then the result is definite: `List<T>` is not `Send`. However, if `T` is `Send` then there is circular dependency.

Rust compiler solves it by [Coinduction](https://rustc-dev-guide.rust-lang.org/solve/coinduction.html). In simple terms, coinduction means "assume it's true until proven otherwise". (On the contrary, "induction" means "assume it's false until proven otherwise".) So when `T` is `Send`, assume `List<T>` is also `Send`.

## Circular reference in math

### Circular proof

[Circular proof](https://en.wikipedia.org/wiki/Circular_reasoning): if A then B, if B then A. Circular proof is wrong. It can prove neither A nor B.

Example in statistics: After collecting data, remove the outliers in data. Then verify that the data follows Gaussian distribution. That verification is wrong because removing outlier relies on the assumption that it's thin-tail distribution.

> An error rate can be measured. The measurement, in turn, will have an error rate. The measurement of the error rate will have an error rate ...
> 
> We can use the same argument by replacing "measurement" by "estimation" (say estimating the future value of an economic variable, the rainfall in Brazil, or the risk of a nuclear accident). 
> 
> What is called a regress argument by philosophers can be used to put some scrutiny on quantitative methods or risk and probability. The mere existence of such regress argument will lead to two different regimes, both leading to the necessity to raise the values of small probabilities, and one of them to the necessity to use power law distributions.
> 
> \- N. N. Taleb, [Link](https://www.fooledbyrandomness.com/notebook.htm)

### Russel's paradox

The set that indirectly includes itself cause [Russel's paradox](https://en.wikipedia.org/wiki/Russell%27s_paradox).

Let R be the set of all sets that are not members of themselves. R contains R deduces R should not contain R, and vice versa. Set theory carefully avoids cirular reference.

### Y combinator

Raw lambda calculus doesn't allow directly self-reference. It doesn't allow directly writing "recursive function". But it can be workarounded by Y combinator:


$$
Y = \lambda f . (\lambda x . f (x \ x)) (\lambda x . f (x \ x))
$$

Written in TypeScript:

```typescript
type Func<Input, Output> = (input: Input) => Output;

type SelfAcceptingFunc<Input, Output> = (s: SelfAcceptingFunc<Input, Output>) => Func<Input, Output>;

function Y<Input, Output>(
    f: (s: Func<Input, Output>) => Func<Input, Output>
): Func<Input, Output> {
    // temp = λ x . f (x x)
    let temp: SelfAcceptingFunc<Input, Output> = 
        (x: SelfAcceptingFunc<Input, Output>) => f (input => x(x)(input));
        // Note: cannot write f(x(x)), it will deadloop
    return temp(temp);
}

const factorial = Y((f: (a: number) => number) => (n) => n > 1 ? n * f(n - 1) : 1);

console.log(factorial(4));
```

Note that the type of Y combinator requires self-reference, although Y combinator's expression itself doesn't require self-reference.

Y combinator gives the fixed point of a lambda term. $Y f = f \ (Y f)$.

### Gödel's incompleteness theorem

It applies to the formal system. The formal system can deterministically verify whether a proof is true. The formal system also can encode the symbols/statements/proofs in the formal system itself.

Firstly encode symbols, statements and proofs into data. The statements that contain free variables (e.g. x is a free variable in "x is an even number") can also be encoded. It can represent "functions" and even "higher-order functions". It can substitute a free variable with another thing (and do renaming to avoid name collision). It can "evaluate function".

Specifically, Gödel encodes symbols/statements/proofs into integers. But there are many ways of encoding, and which exact way of encoding is not important.

Define:

- `is_proof(theory, proof)` determines whether a proof successfully proves a theory. It's doable in a formal system.
- `provable(theory)` gives a boolean value, telling whether there exists a `proof` that satisfies `is_proof(theory, proof)`.
- `unprovable(theory)` negates result of `provable(theory)`

Then it uses the same form as Y combinator $(\lambda x . f (x \ x)) (\lambda x . f (x \ x))$:

- Define `H(x) = unprovable(x(x))`. This corresponds to $\lambda x. f (x \ x)$ where $f$ is `unprovable`.
- Define `G = H(H)`. This corresponds to $(\lambda x . f (x \ x)) (\lambda x . f (x \ x))$.

Then `G = H(H) = unprovable(H(H)) = unprovable(G)`. It creates a self-referencial statement: `G`  means `G` is not provable. If `G` is true, then `G` is not provable. If `G` is false then `G` is provable which is a paradox. 

So the consistent formal system will have non-provable true statement.

## Related

[Understanding Real-World Concurrency Bugs in Go](https://songlh.github.io/paper/go-study.pdf)

[Weakening Cycles So That Turing Can Halt](https://pling.jondgoodwin.com/post/weakening-cycles/)

[A Universal Approach to Self-Referential Paradoxes, Incompleteness and Fixed Points](https://arxiv.org/pdf/math/0305282)

[Quick takes on the recent OpenAI public incident write-up](https://surfingcomplexity.blog/2024/12/14/quick-takes-on-the-recent-openai-public-incident-write-up/)

