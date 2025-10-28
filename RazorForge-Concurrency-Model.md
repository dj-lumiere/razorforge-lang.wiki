# RazorForge Concurrency Model (Multi-threaded)

## Overview

This document covers **multithreaded concurrency** in RazorForge. For single-threaded memory management,
see [RazorForge Memory Model](RazorForge-Memory-Model).

**Core Multi-threaded Types (4 types + syntax + 1 lock-free):**

**Thread-safe wrappers:**

- **`ThreadShared<T, Policy>`**: Thread-safe reference counting with configurable locking policy (Arc+Lock)
- **`ThreadWatched<T, Policy>`**: Thread-safe weak references (Weak)

**Thread-safe runtime locks:**

- **`ThreadWitnessed<T>`**: Thread-safe shared read access (from `threadwitnessing` on `ThreadShared<T>`)
- **`ThreadSeized<T>`**: Thread-safe exclusive access (from `threadseizing` on `ThreadShared<T>`)

**Lock-free:**

- **`Atomic<T>`**: Lock-free atomic operations

**Parser syntax**: `threadseizing`, `threadwitnessing`

**Locking Policies:**

- **`Mutex`**: Uses Mutex (Arc+Mutex)—only exclusive locking
- **`MultiReadLock`**: Uses RwLock (Arc+RwLock)—supports both exclusive and shared locking

**Standard Library (2 types):**

- **`Channel<T>`**: Message passing between threads
- **`ThreadSignalCaster`**: Condition variables

---

## Table of Contents

- [Core Principles](#core-principles)
- [Data Race Prevention Strategies](#data-race-prevention-strategies)
- [Quick Reference](#quick-reference)
- [Choosing the Right Primitive](#choosing-the-right-primitive)
- [Lock Syntax for ThreadShared](#lock-syntax-for-threadshared)
- [Thread Safety Primitives](#thread-safety-primitives)
- [Weak References: ThreadWatched](#weak-references-threadwatchedt-policy)
- [Downgrading ThreadSeized to Witnessed](#downgrading-threadseized-to-witnessed)
- [Atomic Operations](#atomic-operations)
- [Channels (Message Passing)](#channels-message-passing)
- [Spawning Threads](#spawning-threads)
- [Common Patterns](#common-patterns)
- [Additional Standard Library Primitives](#additional-standard-library-primitives)
- [Best Practices](#best-practices)
- [Performance Considerations](#performance-considerations)
- [Error Handling](#error-handling)
- [Comparison with Cake](#comparison-with-cake)
- [Summary](#summary)

---

## Core Principles

- **Explicit locking**: Lock scope is always visible in code
- **Scoped access patterns**: Locks automatically released at scope end
- **No hidden costs**: Performance implications are clear
- **Full control**: Choose exactly when and how to synchronize
- **Zero-cost abstractions**: Compiles to efficient machine code
- **Data race prevention**: Four complementary strategies ensure thread safety

---

## Data Race Prevention Strategies

Data races are among the most dangerous bugs in concurrent programming, leading to undefined behavior, corruption, and
security vulnerabilities. RazorForge prevents data races through **four complementary strategies**, ensuring that **no
more than one writer OR multiple coordinated readers** can access data simultaneously.

### The Four Strategies

#### 1. **Mutual Exclusion** (Mutex/RwLock-based)

**Approach:** Explicit locks control access to shared data.

**Primitives:**

- `ThreadShared<T, Mutex>` with `threadseizing` (exclusive access)
- `ThreadShared<T, MultiReadLock>` with `threadseizing` (write) and `threadwitnessing` (read)

**How it prevents data races:**

- **Mutex policy:** Only one thread can hold the lock at a time (exclusive access)
- **MultiReadLock policy:** Either one writer OR multiple readers (never both simultaneously)
- Compiler enforces lock acquisition before access
- Automatic lock release at scope end prevents accidental holding

**Example:**

```razorforge
let shared = counter.thread_share!(policy: MultiReadLock)

# Multiple readers can access concurrently
threadwitnessing shared as r1 {
    show(r1.value)  # Safe: read-only
}

threadwitnessing shared as r2 {
    show(r2.value)  # Safe: concurrent reads allowed
}

# Writer has exclusive access
threadseizing shared as w {
    w.value = 100  # Safe: no other readers or writers
}
```

**When to use:** Shared mutable state that multiple threads need to access.

---

#### 2. **Atomic Operations** (Lock-free)

**Approach:** Hardware-level atomic operations guarantee atomicity without locks.

**Primitives:**

- `Atomic<T>` with operations like `fetch_add`, `compare_exchange`, `store`, `load`

**How it prevents data races:**

- CPU guarantees atomic read-modify-write operations
- Memory ordering ensures visibility across threads
- No intermediate states visible to other threads
- Compare-and-swap enables lock-free algorithms

**Example:**

```razorforge
let counter = Atomic(0)

# Multiple threads can safely increment
counter.fetch_add(1)  # Atomic: indivisible operation
counter.fetch_add(1)  # No data race possible

let value = counter.load()  # Atomic read
```

**When to use:** Simple counters, flags, or reference counts where lock-free performance matters.

---

#### 3. **Message Passing** (Ownership transfer)

**Approach:** Data is never shared; ownership is transferred between threads via channels.

**Primitives:**

- `Channel<T>` with `Sender<T>` and `Receiver<T>`

**How it prevents data races:**

- **Ownership semantics:** Only one thread owns data at a time
- Sending transfers ownership from sender to receiver (invalidates source)
- No shared mutable state—data ownership is transferred with source invalidation, not shared
- Type system enforces "no aliasing" across thread boundaries

**Example:**

```razorforge
let (tx, rx) = Channel<Data>()

# Thread 1: Send data (transfers ownership)
let data = Data(value: 42)
tx.send(data)  # Ownership transferred to channel, data becomes deadref
# data is no longer accessible here (invalidated)

# Thread 2: Receive data (receives ownership)
when rx.receive() {
    else data => {
        # Now we own data exclusively
        data.value = 100  # Safe: no other thread has access
    }
}
```

**When to use:** Communication between threads where data flow is unidirectional.

---

#### 4. **Condition Synchronization** (Wait/notify)

**Approach:** Threads wait (halt) for specific conditions and are awakened when the condition is met.

**Primitives:**

- `ThreadSignalCaster` (condition variables) with `wait`, `notify_one`, `notify_all`

**How it prevents data races:**

- **Coordinated access:** Threads wait for safe access conditions
- `wait()` atomically releases lock and puts thread to sleep
- `notify_one()/notify_all()` wakes waiting threads
- Woken threads re-acquire lock before accessing data
- Prevents busy-waiting and ensures synchronized state transitions

**Example:**

```razorforge
let caster = ThreadSignalCaster()
let queue = Queue().thread_share!(policy: Mutex)

# Consumer: Wait for data
threadseizing queue as q {
    while q.is_empty() {
        caster.wait(q)  # Atomically: release lock → sleep → re-acquire on wake
    }
    let item = q.pop()  # Safe: we hold lock and queue is non-empty
}

# Producer: Signal when data is ready
threadseizing queue as q {
    q.push(item)
    caster.notify_one()  # Wake one waiting consumer
}
```

**When to use:** Producer-consumer patterns or waiting for complex state conditions.

---

### Strategy Comparison

| Strategy                      | Mechanism           | Granularity    | Performance  | Complexity | Use Case                                   |
|-------------------------------|---------------------|----------------|--------------|------------|--------------------------------------------|
| **Mutual Exclusion**          | Mutex/RwLock        | Coarse to fine | ~15-35ns     | Low        | General shared mutable state               |
| **Atomic Operations**         | Atomics             | Single value   | ~5-10 cycles | Medium     | Counters, flags, lock-free data structures |
| **Message Passing**           | Ownership transfer  | Message-level  | ~20-100ns    | Low        | Communication, pipelines                   |
| **Condition Synchronization** | Condition variables | Event-driven   | Microseconds | Medium     | Producer-consumer, state waiting           |

---

### Understanding ThreadSeized vs ThreadWitnessed

**The naming parallels single-threaded memory management:**

| Single-threaded | Multi-threaded       | Aliasing            | Mutability  |
|-----------------|----------------------|---------------------|-------------|
| `Seized<T>`     | `ThreadSeized<T>`    | ❌ Unique (no alias) | ✅ Mutable   |
| `Witnessed<T>`  | `ThreadWitnessed<T>` | ✅ Copyable (alias)  | ❌ Read-only |

**`ThreadSeized<T>` is unique and cannot be aliased:**

```razorforge
let shared = data.thread_share!(policy: Mutex)

threadseizing shared as ts {
    # The token 'ts' is unique - you CANNOT copy or alias it
    # let ts2 = ts  # ERROR: cannot copy ThreadSeized
    # compare(ts, ts)  # ERROR: cannot pass ThreadSeized twice (it's unique)

    ts.value = 100  # Exclusive mutable access
}
```

**Why "ThreadSeized"?** Just like single-threaded `Seized<T>`, it represents **exclusive ownership** of the data.
You've "seized" exclusive access—no one else can read or write while you hold this token. The token is unique (
non-copyable) because mutable access cannot be aliased.

**`ThreadWitnessed<T>` is copyable and allows aliasing:**

```razorforge
let shared = data.thread_share!(policy: MultiReadLock)

threadwitnessing shared as tw {
    # The token 'tw' is copyable - you can pass it to functions or alias it
    let tw2 = tw  # ✅ Alias the token
    compare(tw, tw)  # ✅ Pass the same token multiple times
    process_readonly(tw)
}
```

**Why this works:** The `ThreadWitnessed<T>` token is just a read-only view that can be copied. Since it only allows
immutable access, aliasing is safe—you're just creating multiple read-only references to the same data.

**Multiple threads can also acquire read locks concurrently:**

```razorforge
let shared = data.thread_share!(policy: MultiReadLock)

# Multiple threads can hold read locks simultaneously
# Thread 1
threadwitnessing shared as r1 { show(r1.value) }

# Thread 2 (concurrent!)
threadwitnessing shared as r2 { show(r2.value) }
```

The RwLock allows multiple readers to hold locks at the same time, preventing writers from accessing the data.

**When to prefer alternatives:**

While read locks are safe and efficient, consider these patterns for specific scenarios:

- **Message passing for snapshots:**

```razorforge
let (tx, rx) = Channel<Snapshot>()

threadseizing data as d {
    # Periodically publish snapshots
    tx.send(d.snapshot())
}

# Readers receive snapshots (no locking at all)
when rx.receive() {
    else snapshot => process(snapshot)
}
```

Benefits:

- ✅ Zero lock contention
- ✅ Predictable performance
- ✅ No writer starvation
- ✅ Better cache behavior

- **Atomic loads for simple values:**

```razorforge
let counter = Atomic(0)
let value = counter.load()  # No lock needed
```

**Trade-offs:**

- **`threadwitnessing`**: True shared access, token is copyable/aliasable within the lock scope, lock overhead (~10-20ns
  per acquisition)
- **Message passing**: No locks, but creates data copies
- **Atomics**: Lock-free, but only for simple types

**Key insight:** The `ThreadWitnessed<T>` token doesn't need special "reading tokens" because the token itself is
already
copyable. You can pass it around, alias it, and use it multiple times within the same lock scope—it's just a read-only
reference, so aliasing is inherently safe.

Choose based on your access patterns and performance requirements.

## Quick Reference

```razorforge
# Core - Multi-threaded with Mutex (default)
let ts = data.thread_share!()                  # ThreadShared<T, Mutex> (Mutex is default)
let ts = data.thread_share!(policy: Mutex)     # Explicit Mutex policy
threadseizing ts as s { s.value = 100 }        # ThreadSeized<T> - exclusive only

# Core - Multi-threaded with MultiReadLock (RwLock)
let tsr = data.thread_share!(policy: MultiReadLock) # ThreadShared<T, MultiReadLock>
threadseizing tsr as s { s.value = 100 }            # ThreadSeized<T> - exclusive (write)
threadwitnessing tsr as w { show(w.value) }         # ThreadWitnessed<T> - shared (read)

# Weak references
let tw = ts.thread_watch!()                         # ThreadWatched<T, Mutex>

# Core - Lock-free
let counter = Atomic(0)                             # Atomic<T>
counter.fetch_add(1)

# Stdlib - Message Passing
let (tx, rx) = Channel<Message>()                   # Channel<T>
tx.send(msg)
rx.receive()
```

## Choosing the Right Primitive

**Use ThreadShared with Mutex when:**

- Multiple threads need to access and modify the same data
- Write-heavy workload (mostly mutations)
- Simplest and fastest for exclusive access
- You don't need concurrent reads

**Use ThreadShared with MultiReadLock when:**

- Multiple threads need to access and modify the same data
- Read-heavy workload (90%+ reads)
- Multiple threads need to read concurrently
- Willing to pay ~5ns overhead for write flexibility

**Use Channel (Message Passing) when:**

- Threads communicate but don't share state
- You can pass ownership of data between threads
- You want clearer data flow and easier reasoning

**Use Atomic (Lock-Free) when:**

- Simple counters, flags, or reference counts
- Performance-critical code with high contention
- Building lock-free data structures (expert level)

**Use ThreadWatched (Weak References) when:**

- Breaking reference cycles in shared data structures
- Implementing caches that don't prevent cleanup
- Observer patterns without memory leaks

---

## Lock Syntax for ThreadShared

`ThreadShared<T, Policy>` provides different locking modes based on the policy:

### Locking Policy Choice

```razorforge
# Default: Mutex policy (exclusive only)
let default_data = data.thread_share!()  # Uses Mutex by default

# Explicit Mutex policy
let mutex_data = data.thread_share!(policy: Mutex)

# MultiReadLock policy (RwLock) - supports concurrent reads
let rwlock_data = data.thread_share!(policy: MultiReadLock)
```

**Policy determines internal implementation:**

- `Mutex` → `Arc<Mutex<T>>` (~15-30ns for locks) — **Default policy**
- `MultiReadLock` → `Arc<RwLock<T>>` (~10-20ns for read, ~20-35ns for write)

### `threadseizing` — Exclusive Lock

**Syntax:** `threadseizing <thread_shared> as <handle> { ... }`

**Works with both policies:**

```razorforge
# With Mutex (Mutex)
let ts = counter.thread_share!(policy: Mutex)
threadseizing ts as c {
    c.value = 100
    c.increment()
}  # Mutex lock released

# With MultiReadLock (RwLock)
let tsr = counter.thread_share!(policy: MultiReadLock)
threadseizing tsr as c {
    c.value = 100
    c.increment()
}  # Write lock released
```

**What happens:**

1. Acquires **exclusive lock** (Mutex for Mutex, Write lock for MultiReadLock)
2. `c` is a `ThreadSeized<Counter>` token with mutable access
3. Lock is held for the entire block
4. Lock is **automatically released** at scope end

**Type:** `ThreadSeized<T>` - exclusive mutable access

### `threadwitnessing` — Shared Read Lock (MultiReadLock only)

**Syntax:** `threadwitnessing <thread_shared> as <handle> { ... }`

**Only works with MultiReadLock policy:**

```razorforge
# ✅ WORKS - MultiReadLock policy
let tsr = counter.thread_share!(policy: MultiReadLock)
threadwitnessing tsr as r {
    show(r.value)
    let copy = r.value
}  # Read lock released

# ❌ ERROR - Mutex policy doesn't support threadwitnessing
let ts = counter.thread_share!(policy: Mutex)
threadwitnessing ts as r { ... }  # COMPILE ERROR
```

**What happens:**

1. Acquires **read lock** (shared — multiple concurrent readers allowed)
2. `r` is a `ThreadWitnessed<Counter>` token with read-only access
3. Lock is held for the entire block
4. Lock is **automatically released** at scope end

**Type:** `ThreadWitnessed<T>` - shared read-only access

**Key benefit:** Multiple threads can hold read locks simultaneously!

```razorforge
let shared = data.thread_share!(policy: MultiReadLock)

# Thread 1
threadwitnessing shared as r1 {
    show(r1.value)  # Can read
}

# Thread 2 (concurrent!)
threadwitnessing shared as r2 {
    show(r2.value)  # Can also read at the same time!
}
```

### When to Use Each

**With Mutex policy:**

- **`threadseizing`**: exclusive access (mutex)

**With MultiReadLock policy:**

- **`threadseizing`**: Exclusive write access
- **`threadwitnessing`**: Shared read access (multiple threads can read concurrently)

**Works on:**

- `ThreadShared<T, Policy>`

**Does NOT work on:**

- `Shared<T>`: Single-threaded only

---

## Thread Safety Primitives

### `ThreadShared<T, Policy>`

**ThreadShared** provides thread-safe shared state using atomic reference counting (Arc) and a configurable locking
strategy.

```razorforge
entity Counter {
    value: s32

    recipe increment() {
        me.value += 1
    }
}

let counter = Counter(value: 0)

# Choose policy at creation
let ts_mutex = counter.thread_share!(policy: Mutex)      # Arc<Mutex<T>>
let ts_rwlock = counter.thread_share!(policy: MultiReadLock)  # Arc<RwLock<T>>
```

**Properties:**

- **Arc** (atomic reference counting) keeps data alive
- **Policy** determines locking mechanism:
    - `Mutex`: Mutex (exclusive only, ~15-30ns)
    - `MultiReadLock`: RwLock (supports concurrent reads, ~10-35ns)
- **Explicit locking** required to access contents
- **Choice at creation**: Decide based on workload

### Multiple Locking Blocks

```razorforge
let shared = counter.thread_share!(policy: Mutex)

threadseizing shared as c {
    c.increment()
}  # Lock released

threadseizing shared as c {
    c.increment()
}  # Lock acquired again
```

Each `threadseizing` block acquires and releases the lock independently.

### Policy in Action

```razorforge
# Mutex - write-heavy workload
let cache = Cache().thread_share!(policy: Mutex)
threadseizing cache as c {
    c.update("key", "value")
    c.update("key2", "value2")
}

# MultiReadLock - read-heavy workload
let config = Config().thread_share!(policy: MultiReadLock)

# Many concurrent readers
threadwitnessing config as r {
    show(r.setting)
}

# Occasional exclusive writer
threadseizing config as w {
    w.setting = new_value
}
```

### Batching Operations

For better performance, batch multiple operations in a single lock:

```razorforge
# Bad: Multiple lock acquisitions
threadseizing shared as c {
    c.increment()
}
threadseizing shared as c {
    c.increment()
}
threadseizing shared as c {
    c.increment()
}

# Good: Single lock acquisition
threadseizing shared as c {
    c.increment()
    c.increment()
    c.increment()
}
```

**Performance impact:** Lock acquisition has overhead (~15-30ns uncontended). Batching reduces this overhead.

---

## Weak References: `ThreadWatched<T, Policy>`

**ThreadWatched** is a thread-safe weak reference that doesn't keep the data alive. It provides symmetry with
single-threaded `Watched<T>`.

**Symmetry:**

- Single-threaded: `Shared<T>` (Rc) and `Watched<T>` (Weak)
- Multi-threaded: `ThreadShared<T, Policy>` (Arc+Lock) and `ThreadWatched<T, Policy>` (Weak+Lock)
    - `ThreadShared<T, Mutex>` → `Arc<Mutex<T>>`
    - `ThreadShared<T, MultiReadLock>` → `Arc<RwLock<T>>`
    - `ThreadWatched<T, Mutex>` → `Weak<Mutex<T>>`
    - `ThreadWatched<T, MultiReadLock>` → `Weak<RwLock<T>>`

```razorforge
let counter = Counter(value: 0)
let strong = counter.thread_share!(policy: Mutex)  # ThreadShared<T, Mutex>
let weak = counter.thread_watch!()                 # ThreadWatched<T, Mutex>

strong.invalidate!()
# Last strong reference gone
# Data is deallocated

# Weak reference can't access data anymore
when weak.try_upgrade() {
    is None => {
        show("Data was deallocated")
    },
    else ts => {
        threadseizing ts as s {
            s.increment()
        }
    }
}
```

**Use cases**:

- Breaking reference cycles
- Caches that don't prevent cleanup
- Observer patterns without memory leaks

**Note**: ThreadWatched depends on ThreadShared—you can't have weak references without strong references to upgrade
from.

## Downgrading ThreadSeized to Witnessed

You can create a read-only view from a unique seized reference (same as single-threaded `Seized` → `Witnessed`):

```razorforge
threadseizing shared as s {
    s.value = 100  # Mutable access (s is unique, cannot be aliased)

    viewing s as v {
        # Downgrade to read-only (still holding lock)
        # Now 'v' is copyable/aliasable within this scope
        show(v.value)
        read_only_function(v)
        let v2 = v  # ✅ Can alias 'v' because it's read-only
    }

    s.value = 200  # Back to mutable unique access
}
```

**Why this is useful**:

- Convert unique mutable access (`ThreadSeized`) to copyable read-only access (`Witnessed`)
- Pass read-only views to functions that shouldn't mutate
- Maintain type safety—the type system prevents mutation through `v`
- Mirrors single-threaded `Seized<T>` → `Witnessed<T>` downgrading

---

## Atomic Operations

For simple counters and flags, use lock-free atomics:

```razorforge
entity AtomicCounter {
    count: Atomic<s32>

    recipe increment() {
        me.count.fetch_add(1)  # Lock-free!
    }

    recipe get() -> s32 {
        return me.count.load()
    }
}

let counter = AtomicCounter(count: Atomic(0))

# Multiple threads can increment without locks
counter.increment()
counter.increment()
let value = counter.get()
```

**Atomic operations:**

- `load()`: Read current value
- `store(value)`: Write new value
- `fetch_add(n)`: Add and return old value
- `fetch_sub(n)`: Subtract and return old value
- `compare_exchange(expected, new)`: CAS operation

**When to use:**

- Simple counters and flags
- Lock-free algorithms
- High-contention scenarios
- Reference counting (Arc uses atomics internally)

**Performance:** ~5–10 cycles (vs ~15–30 ns for uncontended mutex)

---

## Channels (Message Passing)

For communication between threads, use channels:

```razorforge
# Create a channel
let (tx, rx) = Channel<Message>()

# Spawn thread with receiver
spawn({
    loop {
        when rx.receive() {
            is None => break,  # Channel closed
            else msg => process(msg)
        }
    }
})

# Send messages
tx.send(Message("Hello"))
tx.send(Message("World"))
```

**Channel types:**

- `Sender<T>` - Send end (can be cloned)
- `Receiver<T>` - Receive end (unique)

**Operations:**

- `send(value)` - Send a message (blocks if channel full)
- `receive()` - Receive a message (returns `Maybe<T>`)

---

## Spawning Threads

```razorforge
# Spawn a thread
let handle = spawn({
    show("Hello from thread!")
})

# Wait for thread to finish
handle.join()
```

**With shared state:**

```razorforge
let counter = Counter(value: 0).thread_share!()  # Uses default Mutex policy

let handles = List<JoinHandle>()

for i in 0 to 10 {
    let shared = counter  # ThreadShared can be copied (clones Arc)
    let handle = spawn({
        threadseizing shared as c {
            c.increment()
        }
    })
    handles.push(handle)
}

# Wait for all threads
for handle in handles {
    handle.join()
}

threadseizing counter as c {
    show(c.value)  # Output: 10
}
```

## Common Patterns

### Worker Pool with Channels

```razorforge
record Task {
    id: s32,
    data: Text
}

let (tx, rx) = Channel<Task>()

# Spawn worker threads
let handles = List<JoinHandle>()
for i in 0 to 4 {
    let receiver = rx  # Channel can be cloned
    let handle = spawn({
        loop {
            when receiver.receive() {
                is None => break,
                else task => {
                    show("Processing task {task.id}")
                    process(task)
                }
            }
        }
    })
    handles.push(handle)
}

# Send work
for task in tasks {
    tx.send(task)
}

# Cleanup
drop(tx)  # Close channel
for handle in handles {
    handle.join()
}
```

### Shared Cache

```razorforge
entity Cache {
    data: Dict<Text<letter>, Text<letter>>
}

let cache = Cache(data: Dict()).thread_share!()  # Default Mutex policy

# Multiple threads can access
threadseizing cache as c {
    c.data.insert("key", "value")
}

threadseizing cache as c {
    when c.data.get("key") {
        is None => show("Not found"),
        else value => show(value)
    }
}
```

### Reference-Counted Service

```razorforge
entity Logger {
    file: File

    recipe log(message: Text<letter>) {
        me.file.write(message)
    }
}

let logger = Logger(file: File.open("log.txt")).thread_share!()  # Default Mutex

# Clone the Arc for each thread
let logger1 = logger
let logger2 = logger

spawn({
    threadseizing logger1 as l {
        l.log("Thread 1")
    }
})

spawn({
    threadseizing logger2 as l {
        l.log("Thread 2")
    }
})

# Logger is dropped when last reference is dropped
```

---

## Additional Standard Library Primitives

Beyond the core primitives, the standard library also includes:

### ThreadSignalCaster (Condition Variables)

For producer-consumer patterns with efficient waiting:

```razorforge
# Stdlib usage
import concurrency/thread_signal_caster

let caster = ThreadSignalCaster()
let queue = Queue().thread_share!()  # Default Mutex policy

# Consumer waits efficiently for signal
threadseizing queue as q {
    while q.is_empty() {
        caster.wait(q)  # Release lock, sleep, re-acquire when signaled
    }
    let item = q.pop()
}

# Producer casts signal to waiting threads
threadseizing queue as q {
    q.push(item)
    caster.notify_one()  # Wake one waiting thread
}
```

**Implementation:** CondVar (condition variable primitive)

**When to use:**

- Producer-consumer patterns with blocking
- Waiting for state changes (e.g., "wait until count >= 10")
- Event notification between threads

**Why in stdlib:** Channel solves most message-passing needs more safely. ThreadSignalCaster is for performance-critical
scenarios where you need fine-grained control over waiting and signaling.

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
    - Hide `ThreadShared` inside entity methods
    - Provide clean API without exposing locks
    - Example:
   ```razorforge
   entity ThreadSafeCounter {
       inner: ThreadShared<Counter>

       recipe increment() {
           threadseizing me.inner as c {
               c.value += 1
           }
       }
   }
   ```

5. **Use atomics for simple cases**
    - Counters, flags, reference counts
    - Lock-free is faster and simpler
    - But only for simple operations

---

## Performance Considerations

| Operation                        | Cost                 | Notes         |
|----------------------------------|----------------------|---------------|
| `thread_share!()`                | Arc allocation       | One-time cost |
| Clone Arc                        | Atomic increment     | ~5ns          |
| `threadwitnessing` (uncontended) | Read lock            | ~10-20ns      |
| `threadseizing` (uncontended)    | Write lock           | ~20-35ns      |
| `threadseizing` (contended)      | Block + context swap | Microseconds+ |
| `atomic.fetch_add()`             | Lock-free            | ~5-10 cycles  |
| Channel send (unbuffered)        | Synchronization      | ~100ns        |
| Channel send (buffered)          | Queue operation      | ~20-50ns      |

**Optimization tips:**

1. **Use `threadwitnessing` for read-heavy workloads**—Multiple readers can access concurrently
2. **Batch operations** in single `threadseizing` block
3. **Keep critical sections short**—Release locks quickly
4. **Use atomics for simple counters**—Lock-free is faster
5. **Prefer message passing** for complex workflows
6. **Avoid lock contention**—Partition data if possible

---

## Error Handling

**Poison on panic:** If a thread panics while holding a lock, the mutex becomes "poisoned":

```razorforge
threadseizing shared as c {
    crash!("Something went wrong!")
}  # Lock is poisoned

# Other threads detect poisoning
when shared.check_lock() {
    is Error err => {
        # Lock was poisoned, but can still access data
        let guard = err.into_inner()
        # Recover or propagate error
    },
    else guard => { /* Normal access */ }
}
```

---

## Comparison with Cake

### Cake: Automatic Actor Model

```cake
shared let counter = Counter(value: 0)

# Method calls are messages
counter.increment()  # Automatic locking
counter.increment()
```

**Characteristics:**

- Simple syntax
- Safe by default
- Hidden message-passing overhead
- No control over lock scope

### RazorForge: Explicit Locking

```razorforge
let counter = Counter(value: 0).thread_share!()

threadseizing counter as c {
    c.increment()
    c.increment()
}
```

**Characteristics:**

- Explicit lock scope
- Batch operations for performance
- No hidden overhead
- Full control over synchronization

---

## Summary

RazorForge's concurrency model is split between core and stdlib:

**Core language (4 types + syntax + 1 lock-free):**

- **ThreadShared<T, Policy>** - Multi-threaded reference counting with configurable locking
    - `Mutex` policy → `Arc<Mutex<T>>`
    - `MultiReadLock` policy → `Arc<RwLock<T>>`
- **ThreadWatched<T, Policy>** - Multi-threaded weak references
    - `Mutex` policy → `Weak<Mutex<T>>`
    - `MultiReadLock` policy → `Weak<RwLock<T>>`
- **ThreadSeized<T>** - Thread-safe exclusive access (from `threadseizing`)
- **ThreadWitnessed<T>** - Thread-safe shared access (from `threadwitnessing`, MultiReadLock only)
- **Atomic<T>** - Lock-free operations
- **Parser syntax:** `threadseizing`, `threadwitnessing`

**Standard library (2 types):**

- **Channel<T>**—Message passing
- **ThreadSignalCaster**—Condition variables

**Benefits:**

✅ **Focused**—4 core types + 1 lock-free + 2 stdlib tools (simple!)
✅ **Flexible**—One `ThreadShared<T, Policy>` type with configurable locking
✅ **Choice at creation**—Pick `Mutex` (Mutex) or `MultiReadLock` (RwLock) based on workload
✅ **Explicit control**—Lock scope is always visible (`threadseizing`, `threadwitnessing`)
✅ **Scoped safety**—Automatic unlock prevents leaks (via core syntax)
✅ **Concurrent reads**—Multiple threads can read simultaneously with `MultiReadLock` policy
✅ **Type safety**—`threadwitnessing` only compiles with `MultiReadLock` policy
✅ **Predictable**—No hidden overhead or surprises
✅ **Thread-safety explicit**—Single-threaded vs multi-threaded types are clearly distinguished
✅ **Data race prevention**—Four complementary strategies ensure thread safety
✅ **Heist-themed consistency**—Naming parallels single-threaded memory model

**Core pattern:**

```razorforge
# 1. Create thread-safe reference with policy
let shared = data.thread_share!(policy: Mutex)     # Mutex
let rwshared = data.thread_share!(policy: MultiReadLock) # RwLock

# 2. Lock to access
threadseizing shared as s {
    s.mutate()
}

threadwitnessing rwshared as w {  # Concurrent reads
    show(w.value)
}

# 3. Lock released automatically
```

**The philosophy:**

- **Core language:** All memory management (single & multi-threaded) + atomics
    - Single-threaded: `Viewed<T>`, `Hijacked<T>`, `Witnessed<T>`, `Seized<T>`, `Shared<T>`, `Watched<T>`, `Snatched<T>`
    - Multi-threaded: `ThreadShared<T, Policy>`, `ThreadWatched<T, Policy>`, `ThreadSeized<T>`, `ThreadWitnessed<T>`
    - Lock-free: `Atomic<T>`
    - Parser syntax: `viewing`, `hijacking`, `threadseizing`, `threadwitnessing`
- **Standard library:** Communication and synchronization
    - Message passing: `Channel<T>`
    - Synchronization: `ThreadSignalCaster`
- **External libraries:** Everything else (async/await, thread pools, custom patterns)

For systems programming where performance and control matter, RazorForge's focused model provides what you need without
overwhelming you with choices. The language core handles all memory management (including atomics), while the standard
library provides specialized communication and synchronization tools.

**Key insight:** `ThreadShared<T, Policy>` uses a configurable locking policy, giving you the flexibility to choose
between:

- **`Mutex`** - Pure mutex (`Arc<Mutex<T>>`) for write-heavy workloads
- **`MultiReadLock`** - Reader-writer lock (`Arc<RwLock<T>>`) for read-heavy workloads with concurrent reads

Choose the policy at creation based on your access pattern. The type system enforces correct usage — `threadwitnessing`
only compiles with `MultiReadLock` policy!

**The Heist Theme:** Concurrency as a coordinated multi-crew heist - seize exclusive control, witness from multiple
vantage points, coordinate with thread-safe shared loot!

**For single-threaded programming**, see [RazorForge Memory Model](RazorForge-Memory-Model).
