# RazorForge Concurrency Model (Multi-threaded)

## Overview

This document covers **multi-threaded concurrency** in RazorForge. For single-threaded memory management, see [RazorForge Memory Model](RazorForge-Memory-Model).

**Core Multi-threaded Types (5 types + syntax):**
- **`ThreadShared<T, Policy>`** - Thread-safe reference counting with configurable locking policy
- **`ThreadWatched<T>`** - Thread-safe weak references
- **`Locked<T>`** - Thread-safe exclusive access
- **`ReadLocked<T>`** - Thread-safe shared access (only with `ReadWriteLock` policy)
- **`Atomic<T>`** - Lock-free atomic operations
- **Parser syntax:** `locking`, `readlocking`, `writelocking`

**Locking Policies:**
- **`EntireLock`** - Uses Mutex (Arc+Mutex) - only exclusive locking
- **`ReadWriteLock`** - Uses RwLock (Arc+RwLock) - supports both exclusive and shared locking

**Standard Library (2 types):**
- **`Channel<T>`** - Message passing between threads
- **`ThreadSignalCaster`** - Condition variables

---

## Table of Contents

- [Core Principles](#core-principles)
- [Quick Reference](#quick-reference)
- [Choosing the Right Primitive](#choosing-the-right-primitive)
- [Lock Syntax for ThreadShared](#lock-syntax-for-threadshared)
- [Thread Safety Primitives](#thread-safety-primitives)
- [Weak References: ThreadWatched](#weak-references-threadwatchedt)
- [Downgrading Locked to Viewed](#downgrading-locked-to-viewed)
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

## Quick Reference

```razorforge
# Core - Multi-threaded with EntireLock (Mutex)
let ts = data.thread_share!(policy: EntireLock)     # ThreadShared<T, EntireLock>
locking ts as l { l.value = 100 }                   # Locked<T> - exclusive only

# Core - Multi-threaded with ReadWriteLock (RwLock)
let tsr = data.thread_share!(policy: ReadWriteLock) # ThreadShared<T, ReadWriteLock>
locking tsr as l { l.value = 100 }                  # Locked<T> - exclusive (write)
readlocking tsr as r { show(r.value) }              # ReadLocked<T> - shared (read)
writelocking tsr as w { w.value = 200 }             # Locked<T> - explicit write

# Weak references
let tw = ts.thread_watch!()                         # ThreadWatched<T>

# Core - Lock-free
let counter = Atomic(0)                             # Atomic<T>
counter.fetch_add(1)

# Stdlib - Message Passing
let (tx, rx) = channel<Message>()                   # Channel<T>
tx.send(msg)
rx.receive()
```

## Choosing the Right Primitive

**Use ThreadShared with EntireLock when:**

- Multiple threads need to access and modify the same data
- Write-heavy workload (mostly mutations)
- Simplest and fastest for exclusive access
- You don't need concurrent reads

**Use ThreadShared with ReadWriteLock when:**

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
# EntireLock policy (Mutex) - exclusive only
let mutex_data = data.thread_share!(policy: EntireLock)

# ReadWriteLock policy (RwLock) - supports concurrent reads
let rwlock_data = data.thread_share!(policy: ReadWriteLock)
```

**Policy determines internal implementation:**
- `EntireLock` → `Arc\<Mutex\<T\>\>` (~15-30ns for locks)
- `ReadWriteLock` → `Arc\<RwLock\<T\>\>` (~10-20ns for read, ~20-35ns for write)

### `locking` — Exclusive Lock

**Syntax:** `locking <thread_shared> as <handle> { ... }`

**Works with both policies:**

```razorforge
# With EntireLock (Mutex)
let ts = counter.thread_share!(policy: EntireLock)
locking ts as c {
    c.value = 100
    c.increment()
}  # Mutex lock released

# With ReadWriteLock (RwLock)
let tsr = counter.thread_share!(policy: ReadWriteLock)
locking tsr as c {
    c.value = 100
    c.increment()
}  # Write lock released
```

**What happens:**
1. Acquires **exclusive lock** (Mutex for EntireLock, Write lock for ReadWriteLock)
2. `c` is a `Locked<Counter>` token with mutable access
3. Lock is held for the entire block
4. Lock is **automatically released** at scope end

**Type:** `Locked<T>` - exclusive mutable access

### `readlocking` — Shared Read Lock (ReadWriteLock only)

**Syntax:** `readlocking <thread_shared> as <handle> { ... }`

**Only works with ReadWriteLock policy:**

```razorforge
# ✅ WORKS - ReadWriteLock policy
let tsr = counter.thread_share!(policy: ReadWriteLock)
readlocking tsr as r {
    show(r.value)
    let copy = r.value
}  # Read lock released

# ❌ ERROR - EntireLock policy doesn't support readlocking
let ts = counter.thread_share!(policy: EntireLock)
readlocking ts as r { ... }  # COMPILE ERROR
```

**What happens:**
1. Acquires **read lock** (shared - multiple concurrent readers allowed)
2. `r` is a `ReadLocked<Counter>` token with read-only access
3. Lock is held for the entire block
4. Lock is **automatically released** at scope end

**Type:** `ReadLocked<T>` - shared read-only access

**Key benefit:** Multiple threads can hold read locks simultaneously!

```razorforge
let shared = data.thread_share!(policy: ReadWriteLock)

# Thread 1
readlocking shared as r1 {
    show(r1.value)  # Can read
}

# Thread 2 (concurrent!)
readlocking shared as r2 {
    show(r2.value)  # Can also read at the same time!
}
```

### `writelocking` — Explicit Write Lock (ReadWriteLock only)

**Syntax:** `writelocking <thread_shared> as <handle> { ... }`

**Only works with ReadWriteLock policy:**

```razorforge
# ✅ WORKS - ReadWriteLock policy
let tsr = counter.thread_share!(policy: ReadWriteLock)
writelocking tsr as w {
    w.value = 200
}  # Write lock released

# ❌ ERROR - EntireLock doesn't have writelocking (use locking)
let ts = counter.thread_share!(policy: EntireLock)
writelocking ts as w { ... }  # COMPILE ERROR
```

**What happens:** Same as `locking` on ReadWriteLock - acquires exclusive write lock

**Type:** `Locked<T>` - exclusive mutable access

**Note:** `writelocking` and `locking` are equivalent on `ReadWriteLock` policy. Use `writelocking` when you want to be explicit about write access in read-heavy code.

### When to Use Each

**With EntireLock policy:**
- **`locking`** only - exclusive access (mutex)

**With ReadWriteLock policy:**
- **`locking`** - Default for exclusive write access (most common)
- **`readlocking`** - When multiple threads need to read concurrently
- **`writelocking`** - Explicit write lock (same as `locking`, emphasizes intent)

**Works on:**
- `ThreadShared<T, Policy>` only

**Does NOT work on:**
- `Shared<T>` - Single-threaded only (use `hijacking` instead)

---

## Thread Safety Primitives

### `ThreadShared<T, Policy>`

**ThreadShared** provides thread-safe shared state using atomic reference counting (Arc) and a configurable locking strategy.

```razorforge
entity Counter {
    value: s32

    recipe increment() {
        me.value += 1
    }
}

let counter = Counter(value: 0)

# Choose policy at creation
let ts_mutex = counter.thread_share!(policy: EntireLock)      # Arc<Mutex<T>>
let ts_rwlock = counter.thread_share!(policy: ReadWriteLock)  # Arc<RwLock<T>>
```

**Properties:**

- **Arc** (atomic reference counting) keeps data alive
- **Policy** determines locking mechanism:
  - `EntireLock` - Mutex (exclusive only, ~15-30ns)
  - `ReadWriteLock` - RwLock (supports concurrent reads, ~10-35ns)
- **Explicit locking** required to access contents
- **Choice at creation** - decide based on workload

### Multiple Locking Blocks

```razorforge
let shared = counter.thread_share!(policy: EntireLock)

locking shared as c {
    c.increment()
}  # Lock released

locking shared as c {
    c.increment()
}  # Lock acquired again
```

Each `locking` block acquires and releases the lock independently.

### Policy in Action

```razorforge
# EntireLock - write-heavy workload
let cache = Cache().thread_share!(policy: EntireLock)
locking cache as c {
    c.update("key", "value")
    c.update("key2", "value2")
}

# ReadWriteLock - read-heavy workload
let config = Config().thread_share!(policy: ReadWriteLock)

# Many concurrent readers
readlocking config as r {
    show(r.setting)
}

# Occasional exclusive writer
locking config as w {
    w.setting = new_value
}
```

### Batching Operations

For better performance, batch multiple operations in a single lock:

```razorforge
# Bad: Multiple lock acquisitions
locking shared as c {
    c.increment()
}
locking shared as c {
    c.increment()
}
locking shared as c {
    c.increment()
}

# Good: Single lock acquisition
locking shared as c {
    c.increment()
    c.increment()
    c.increment()
}
```

**Performance impact:** Lock acquisition has overhead (~15-30ns uncontended). Batching reduces this overhead.

---

## Weak References: `ThreadWatched<T>`

**ThreadWatched** is a thread-safe weak reference that doesn't keep the data alive. It provides symmetry with single-threaded `Watched<T>`.

**Symmetry:**

- Single-threaded: `Shared<T>` (Rc) and `Watched<T>` (Weak)
- Multi-threaded: `ThreadShared<T, P>` (Arc+Lock) and `ThreadWatched<T>` (Weak+Lock)
  - `ThreadShared<T, EntireLock>` → Arc\<Mutex\<T\>\>
  - `ThreadShared<T, ReadWriteLock>` → Arc\<RwLock\<T\>\>

```razorforge
let counter = Counter(value: 0)
let strong = counter.thread_share!(policy: EntireLock)  # ThreadShared<T, EntireLock>
let weak = counter.thread_watch!()                      # ThreadWatched<T>

drop(strong)  # Last strong reference gone
# Data is deallocated

# Weak reference can't access data anymore
when weak.try_upgrade() {
    is None => {
        show("Data was deallocated")
    },
    else ts => {
        locking ts as l {
            l.increment()
        }
    }
}
```

**Use cases:**

- Breaking reference cycles
- Caches that don't prevent cleanup
- Observer patterns without memory leaks

**Note:** ThreadWatched depends on ThreadShared - you can't have weak references without strong references to upgrade from.

## Downgrading Locked to Viewed

You can create a read-only view from a locked reference:

```razorforge
locking shared as l {
    l.value = 100  # Mutable access

    viewing l as v {
        # Downgrade to read-only (still holding lock)
        show(v.value)
        read_only_function(v)
    }

    l.value = 200  # Back to mutable
}
```

**Why this is useful:** Pass read-only access to functions that shouldn't mutate, while maintaining type safety.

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

- `load()` - Read current value
- `store(value)` - Write new value
- `fetch_add(n)` - Add and return old value
- `fetch_sub(n)` - Subtract and return old value
- `compare_exchange(expected, new)` - CAS operation

**When to use:**

- Simple counters and flags
- Lock-free algorithms
- High-contention scenarios
- Reference counting (Arc uses atomics internally)

**Performance:** ~5-10 cycles (vs ~15-30ns for uncontended mutex)

---

## Channels (Message Passing)

For communication between threads, use channels:

```razorforge
# Create a channel
let (tx, rx) = channel<Message>()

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
let counter = Counter(value: 0).thread_share!()

let handles = List<JoinHandle>()

for i in 0 to 10 {
    let shared = counter  # ThreadShared can be copied (clones Arc)
    let handle = spawn({
        locking shared as c {
            c.increment()
        }
    })
    handles.push(handle)
}

# Wait for all threads
for handle in handles {
    handle.join()
}

locking counter as c {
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

let (tx, rx) = channel<Task>()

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

let cache = Cache(data: Dict()).thread_share!()

# Multiple threads can access
locking cache as c {
    c.data.insert("key", "value")
}

locking cache as c {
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

let logger = Logger(file: File.open("log.txt")).thread_share!()

# Clone the Arc for each thread
let logger1 = logger
let logger2 = logger

spawn({
    locking logger1 as l {
        l.log("Thread 1")
    }
})

spawn({
    locking logger2 as l {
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
let queue = Queue().thread_share!()

# Consumer waits efficiently for signal
locking queue as q {
    while q.is_empty() {
        caster.wait(q)  # Release lock, sleep, re-acquire when signaled
    }
    let item = q.pop()
}

# Producer casts signal to waiting threads
locking queue as q {
    q.push(item)
    caster.notify_one()  # Wake one waiting thread
}
```

**Implementation:** CondVar (condition variable primitive)

**When to use:**
- Producer-consumer patterns with blocking
- Waiting for state changes (e.g., "wait until count >= 10")
- Event notification between threads

**Why in stdlib:** Channel solves most message-passing needs more safely. ThreadSignalCaster is for performance-critical scenarios where you need fine-grained control over waiting and signaling.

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
           locking me.inner as c {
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

| Operation                    | Cost                 | Notes         |
|------------------------------|----------------------|---------------|
| `thread_share!()`            | Arc allocation       | One-time cost |
| Clone Arc                    | Atomic increment     | ~5ns          |
| `readlocking` (uncontended)  | Read lock            | ~10-20ns      |
| `locking` (uncontended)      | Write lock           | ~20-35ns      |
| `writelocking` (uncontended) | Write lock           | ~20-35ns      |
| `locking` (contended)        | Block + context swap | Microseconds+ |
| `atomic.fetch_add()`         | Lock-free            | ~5-10 cycles  |
| Channel send (unbuffered)    | Synchronization      | ~100ns        |
| Channel send (buffered)      | Queue operation      | ~20-50ns      |

**Optimization tips:**

1. **Use `readlocking` for read-heavy workloads** - Multiple readers can access concurrently
2. **Batch operations** in single `locking` block
3. **Keep critical sections short** - Release locks quickly
4. **Use atomics for simple counters** - Lock-free is faster
5. **Prefer message passing** for complex workflows
6. **Avoid lock contention** - Partition data if possible

---

## Error Handling

**Poison on panic:** If a thread panics while holding a lock, the mutex becomes "poisoned":

```razorforge
locking shared as c {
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

locking counter as c {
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

**Core language (6 types + syntax):**
- **ThreadShared<T, Policy>** - Multi-threaded reference counting with configurable locking
  - `EntireLock` policy → Arc\<Mutex\<T\>\>
  - `ReadWriteLock` policy → Arc\<RwLock\<T\>\>
- **ThreadWatched<T>** - Multi-threaded weak references
- **Locked<T>** - Thread-safe exclusive access (from `locking`/`writelocking`)
- **ReadLocked<T>** - Thread-safe shared access (from `readlocking`, ReadWriteLock only)
- **Atomic<T>** - Lock-free operations
- **Parser syntax:** `locking`, `readlocking`, `writelocking`

**Standard library (2 types):**
- **Channel<T>** - Message passing
- **ThreadSignalCaster** - Condition variables

**Benefits:**

✅ **Focused** - 6 core types + 2 stdlib tools (simple!)
✅ **Flexible** - One `ThreadShared<T, Policy>` type with configurable locking
✅ **Choice at creation** - Pick `EntireLock` (Mutex) or `ReadWriteLock` (RwLock) based on workload
✅ **Explicit control** - Lock scope is always visible (`locking`, `readlocking`, `writelocking`)
✅ **Scoped safety** - Automatic unlock prevents leaks (via core syntax)
✅ **Concurrent reads** - Multiple threads can read simultaneously with `ReadWriteLock` policy
✅ **Type safety** - `readlocking`/`writelocking` only compile with `ReadWriteLock` policy
✅ **Predictable** - No hidden overhead or surprises
✅ **Thread-safety explicit** - Single-threaded vs multi-threaded types are clearly distinguished

**Core pattern:**

```razorforge
# 1. Create thread-safe reference with policy
let shared = data.thread_share!(policy: EntireLock)     # Mutex
let rwshared = data.thread_share!(policy: ReadWriteLock) # RwLock

# 2. Lock to access
locking shared as s {
    s.mutate()
}

readlocking rwshared as r {  # Concurrent reads
    show(r.value)
}

# 3. Lock released automatically
```

**The philosophy:**
- **Core language:** All memory management (single & multi-threaded) + atomics
  - Single-threaded: `Viewed<T>`, `Hijacked<T>`, `Shared<T>`, `Watched<T>`
  - Multi-threaded: `ThreadShared<T, Policy>`, `ThreadWatched<T>`, `Locked<T>`, `ReadLocked<T>`
  - Lock-free: `Atomic<T>`
  - Parser syntax: `viewing`, `hijacking`, `locking`, `readlocking`, `writelocking`
- **Standard library:** Communication and synchronization
  - Message passing: `Channel<T>`
  - Synchronization: `ThreadSignalCaster`
- **External libraries:** Everything else (async/await, thread pools, custom patterns)

For systems programming where performance and control matter, RazorForge's focused model provides what you need without overwhelming you with choices. The language core handles all memory management (including atomics), while the standard library provides specialized communication and synchronization tools.

**Key insight:** `ThreadShared<T, Policy>` uses a configurable locking policy, giving you the flexibility to choose between:
- **`EntireLock`** - Pure mutex (Arc\<Mutex\<T\>\>) for write-heavy workloads
- **`ReadWriteLock`** - Reader-writer lock (Arc\<RwLock\<T\>\>) for read-heavy workloads with concurrent reads

Choose the policy at creation based on your access pattern. The type system enforces correct usage - `readlocking` and `writelocking` only compile with `ReadWriteLock` policy!

**For single-threaded programming**, see [RazorForge Memory Model](RazorForge-Memory-Model).
