# RazorForge Concurrency Model - Patterns & Best Practices

## Navigation

- [Overview](RazorForge-Concurrency-Overview.md)
- [Shared Types & Locking](RazorForge-Concurrency-Shared.md)
- [Atomic & Channels](RazorForge-Concurrency-Primitives.md)
- **[Patterns & Best Practices](RazorForge-Concurrency-Patterns.md)** (You are here)

---

## Thread Spawning Model

RazorForge provides **two thread types** with a unified API:

| Keyword             | Thread Type  | Use Case               |
|---------------------|--------------|------------------------|
| `suspended routine` | Green thread | I/O-bound, lightweight |
| `threaded routine`  | OS thread    | CPU-bound, heavyweight |

Both return `Task<T>` and use `waitfor` to get results.

### Basic Usage

```razorforge
# Green thread (I/O-bound)
suspended routine fetch(url: Text) -> Text {
    return waitfor http.get(url)
}

# OS thread (CPU-bound)
threaded routine compute(data: List<S64>) -> S64 {
    var sum: S64 = 0
    for item in data {
        if is_cancelled() {
            absent  # Cooperative cancellation
        }
        sum += process(item)
    }
    return sum
}
```

### Calling Patterns

```razorforge
# Sequential - wait immediately
let a = waitfor fetch(url)
let b = waitfor compute(data)

# Parallel - get Task<T>, wait later
let t1 = fetch(url1)       # Task<Text>, green thread spawned
let t2 = compute(data)     # Task<S64>, OS thread spawned
let (a, b) = waitfor (t1, t2)  # Wait for both

# With timeout
let result = waitfor compute(big_data) until 10s  # Returns S64 or crash

# Fire-and-forget
send_email("user@example.com")  # Blank-returning, auto-spawns
```

### Task<T> API

`Task<T>` is a record (handle) wrapping runtime-managed state:

```razorforge
record Task<T> {
    routine is_done() -> Bool
    routine is_cancelled() -> Bool
    routine is_running() -> Bool
    routine cancel()
    routine try_progress() -> F64?  # 0.0 to 1.0
}
```

### Error Handling

Error handling is chosen at spawn time:

```razorforge
let t1 = compute!(data)        # Task<S64> — crashes on error
let t2 = try_compute(data)     # Task<S64?> — none on error/cancel
let t3 = check_compute(data)   # Task<Result<S64>> — error info

let result = waitfor t2  # S64? — already wrapped at spawn
```

### With Shared State

```razorforge
threaded routine increment_worker(shared: Shared<Counter, Mutex>) {
    seizing shared as c {
        c.increment()
    }
}

let counter = Counter(value: 0).share()  # Uses default Mutex policy

# Spawn multiple OS threads
let tasks = List<Task<Blank>>()
for i in 0 to 10 {
    let shared = counter  # Shared can be copied (clones Arc)
    tasks.add_last(increment_worker(shared))
}

# Wait for all
for task in tasks {
    waitfor task
}

seizing counter as c {
    show(c.value)  # Output: 10
}
```

### Progress Tracking

```razorforge
threaded routine long_compute!(data: List<S64>) -> S64 {
    var sum: S64 = 0
    let total = data.count()

    for i, item in data.enumerate() {
        if is_cancelled() {
            absent
        }
        report_progress(F64(i) / F64(total))
        sum += process(item)
    }
    return sum
}

let task = long_compute(huge_data)
while task.is_running() {
    let p = task.try_progress() ?? 0.0
    show(f"Progress: {p * 100}%")
    sleep(100ms)
}
let result = waitfor task
```

### Structured Concurrency

Cancelling a parent cancels all child tasks:

```razorforge
threaded routine parent() -> S64 {
    let child1 = compute(data1)
    let child2 = compute(data2)
    return waitfor child1 + waitfor child2
}

let task = parent()
task.cancel()  # Cancels parent AND child1, child2
```

## Common Patterns

### Worker Pool with Channels

```razorforge
record WorkItem {
    id: S32
    data: ValueText<512>
}

threaded routine task_worker(receiver: ChannelReceiver<WorkItem>) {
    loop {
        when receiver.receive() {
            is none => break
            else item => {
                show(f"Processing task {item.id}")
                process(item)
            }
        }
    }
}

let (tx, rx) = Channel<WorkItem>()

# Spawn worker threads
let workers = List<Task<Blank>>()
for i in 0 to 4 {
    let receiver = rx  # Channel can be cloned
    workers.add_last(task_worker(receiver))
}

# Send work
for item in work_items {
    tx.send(item)
}

# Cleanup
tx.close()  # Close channel
for worker in workers {
    waitfor worker
}
```

### Shared Cache

```razorforge
entity Cache {
    var data: Dict<Text, Text>
}

let cache = Cache(data: Dict()).share()  # Default Mutex policy

# Multiple threads can access
seizing cache as c {
    c.data.insert("key", "value")
}

seizing cache as c {
    when c.data.get("key") {
        is none => show("Not found")
        else value => show(value)
    }
}
```

### Reference-Counted Service

```razorforge
entity Logger {
    var file: File
}

routine Logger.log(message: Text) {
    me.file.write(message)
}

threaded routine log_worker(logger: Shared<Logger, Mutex>, message: Text) {
    seizing logger as l {
        l.log(message)
    }
}

let logger = Logger(file: File.open("log.txt")).share()  # Default Mutex

# Shared can be copied (clones Arc)
log_worker(logger, "Thread 1")  # Fire-and-forget (Blank return)
log_worker(logger, "Thread 2")  # Fire-and-forget

# Logger is dropped when last reference is dropped
```

---

## Best Practices

1. **Minimize lock scope**
    - Only lock when necessary
    - Release as soon as possible
    - Avoid holding locks across I/O or expensive operations

2. **Avoid deadlocks**
    - Always acquire locks in the same order
    - Use timeouts if available
    - Consider lock-free alternatives

3. **Prefer message passing**
    - Use channels for complex workflows
    - Clearer data flow than shared state
    - Easier to reason about

4. **Encapsulate locking**
    - Hide `Shared` inside entity methods
    - Provide clean API without exposing locks
    - Example:

    ```razorforge
    entity ThreadSafeCounter {
        var inner: Shared<Counter, Mutex>
    }
    
    routine ThreadSafeCounter.increment() {
        seizing me.inner as c {
            c.value += 1
        }
    }
    ```

5. **Use atomics for simple cases**
    - Counters, flags, reference counts
    - Lock-free is faster and simpler
    - But only for simple operations

---

## Performance Considerations

| Operation                  | Cost                 | Notes         |
|----------------------------|----------------------|---------------|
| `share()`                  | Arc allocation       | One-time cost |
| Clone Arc                  | Atomic increment     | ~5ns          |
| `inspecting` (uncontended) | Read lock            | ~10-20ns      |
| `seizing` (uncontended)    | Write lock           | ~20-35ns      |
| `seizing` (contended)      | Block + context swap | Microseconds+ |
| `atomic.fetch_add()`       | Lock-free            | ~5-10 cycles  |
| Channel send (unbuffered)  | Synchronization      | ~100ns        |
| Channel send (buffered)    | Queue operation      | ~20-50ns      |

**Optimization tips:**

1. **Use `inspecting` for read-heavy workloads**—Multiple readers can access concurrently
2. **Batch operations** in single `seizing` block
3. **Keep critical sections short**—Release locks quickly
4. **Use atomics for simple counters**—Lock-free is faster
5. **Prefer message passing** for complex workflows
6. **Avoid lock contention**—Partition data if possible

---

## Error Handling

**Poison on panic:** If a thread panics while holding a lock, the mutex becomes "poisoned":

```razorforge
seizing shared as c {
    stop!("Something went wrong!")
}  # Lock is poisoned

# Other threads detect poisoning
when shared.check_seize() {
    is Error err => {
        # Lock was poisoned, but can still access data
        let guard = err.into_inner()
        # Recover or propagate error
    }
    else seized => { pass # Normal access }
}
```

---

## Comparison with Suflae

RazorForge and Suflae take fundamentally different approaches to concurrent programming. Suflae uses an automatic actor
model with implicit message passing, while RazorForge uses explicit locking with visible lock scopes.

For a detailed comparison of RazorForge's explicit locking vs Suflae's actor model, including performance implications
and when to choose each approach,
see [RazorForge Design Philosophy - Concurrency](RazorForge-Design-Philosophy#concurrency-razorforge-vs-suflae).

---

## Summary

RazorForge's concurrency model is split between core and stdlib:

**Core language (3 types + syntax + 1 lock-free):**

- **Shared<T, Policy>** - Multi-threaded reference counting with configurable locking
    - `Mutex` policy → `Arc<Mutex<T>>`
    - `MultiReadLock` policy → `Arc<RwLock<T>>`
    - `RejectEdit` policy → `Arc<T>` (no locks, immutable)
- **Tracked<T>** - Weak references to Shared (explicit wrapping)
- **Seized<T>** - Thread-safe exclusive access (from `seizing`)
- **Inspected<T>** - Thread-safe shared read access (from `inspecting`, MultiReadLock only)
- **Atomic<T>** - Lock-free operations
- **Parser syntax:** `inspecting`, `seizing`

**Standard library (2 types):**

- **Channel<T>**—Message passing
- **SignalCaster**—Condition variables

**Benefits:**

✅ **Focused**—3 core types + 1 lock-free + 2 stdlib tools (simple!)  
✅ **Flexible**—One `Shared<T, Policy>` type with 3 policies  
✅ **Choice at creation**—Pick `Mutex`, `MultiReadLock`, or `RejectEdit` based on workload  
✅ **Zero-overhead immutability**—`RejectEdit` policy for lock-free read-only data  
✅ **Explicit control**—Lock scope is always visible (`seizing`, `inspecting`)  
✅ **Scoped safety**—Automatic unlock prevents leaks (via core syntax)  
✅ **Concurrent reads**—Multiple threads can read simultaneously with `MultiReadLock` policy  
✅ **Type safety**—`inspecting` only compiles with `MultiReadLock` policy  
✅ **Unified weak refs**—`Tracked<T>` provides weak references for both single and multi-threaded  
✅ **Predictable**—No hidden overhead or surprises  
✅ **Thread-safety explicit**—Syntax distinguishes single vs multi-threaded (`viewing`/`hijacking` vs `inspecting`/
`seizing`)  
✅ **Data race prevention**—Four complementary strategies ensure thread safety  
✅ **Heist-themed consistency**—Naming parallels single-threaded memory model

**Core pattern:**

```razorforge
# 1. Create thread-safe reference with policy
let shared = data.share<Mutex>()              # Mutex
let rwshared = data.share!(policy: MultiReadLock)    # RwLock
let immutable = config.share!(policy: RejectEdit)    # Unmodifiable

# 2. Lock to access (or direct access for RejectEdit)
seizing shared as s {
    s.mutate()
}

inspecting rwshared as w {  # Concurrent reads
    show(w.value)
}

show(immutable.value)  # Direct access, no locks!

# 3. Lock released automatically (if locked)
```

**The philosophy:**

- **Core language:** All memory management (single & multi-threaded) + atomics
    - Single-threaded: `Viewed<T>`, `Hijacked<T>`, `Shared<T>`, `Tracked<T>`
    - Multi-threaded: `Shared<T, Policy>`, `Inspected<T>`, `Seized<T>`, `Tracked<T, Policy>`
    - Lock-free: `Atomic<T>`
    - Parser syntax: `viewing`, `hijacking` (single-threaded), `inspecting`, `seizing` (multi-threaded)
- **Standard library:** Communication and synchronization
    - Message passing: `Channel<T>`
    - Synchronization: `SignalCaster`
- **External libraries:** Everything else (async/await, thread pools, custom patterns)

For systems programming where performance and control matter, RazorForge's focused model provides what you need without
overwhelming you with choices. The language core handles all memory management (including atomics), while the standard
library provides specialized communication and synchronization tools.

**Key insight:** `Shared<T, Policy>` uses a configurable locking policy, giving you the flexibility to choose
between:

- **`Mutex`** - Pure mutex (`Arc<Mutex<T>>`) for write-heavy workloads
- **`MultiReadLock`** - Reader-writer lock (`Arc<RwLock<T>>`) for read-heavy workloads with concurrent reads
- **`RejectEdit`** - Immutable (`Arc<T>`) for truly read-only data with zero lock overhead

Choose the policy at creation based on your access pattern. The type system enforces correct usage — `inspecting`
only compiles with `MultiReadLock` policy, and mutation is rejected for `RejectEdit`!

**The Heist Theme:** Concurrency as a coordinated multi-crew heist – seize exclusive control, inspect from multiple
vantage points, track the progress, share the loot!

**For single-threaded programming**, see [RazorForge Memory Model](RazorForge-Memory-Model).

---

## See Also

- [Overview](RazorForge-Concurrency-Overview.md) - Core principles and data race prevention
- [Shared Types & Locking](RazorForge-Concurrency-Shared.md) - `Shared<T, Policy>` locking and iteration
- [Atomic & Channels](RazorForge-Concurrency-Primitives.md) - `Atomic<T>`, `Channel<T>`, `SignalCaster`
- [RazorForge Advanced Locking](RazorForge-Advanced-Locking) - Fallible lock acquisition and timeouts
- [RazorForge Memory Model](RazorForge-Memory-Model) - Single-threaded memory management
