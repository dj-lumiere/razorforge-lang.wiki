# RazorForge Concurrency Model

## Overview

RazorForge provides **four focused concurrency primitives** for systems programming. Unlike Cake's automatic actor
model, RazorForge gives you explicit control over synchronization for maximum performance and predictability.

## The Four Primitives

RazorForge's concurrency model consists of exactly **four primitives**, organized by paradigm:

| Paradigm            | Primitive              | Primary Use Case                                                          |
|---------------------|------------------------|---------------------------------------------------------------------------|
| **Shared State**    | ThreadShared + locking | Safe, mutable access to the same data from multiple threads               |
| **Message Passing** | Channel                | Communicating and transferring ownership between threads                  |
| **Lock-Free**       | Atomic                 | Building the highest-performance, expert-level concurrent data structures |
| *(Support)*         | ThreadWatched          | Weak references for breaking cycles (depends on ThreadShared)             |

**That's it.** Everything else (RwLock, CondVar, async/await, thread pools) can be built in libraries if needed.

### Quick Reference

```razorforge
# 1. Shared State (Mutex)
let shared = data.thread_share!()
locking shared as s { s.value = 100 }

# 2. Message Passing (Channels)
let (tx, rx) = channel<Message>()
tx.send(msg)
rx.receive()

# 3. Lock-Free (Atomics)
let counter = Atomic(0)
counter.fetch_add(1)

# 4. Weak References
let weak = data.thread_watch!()
when weak.try_upgrade() { ... }
```

## Choosing the Right Primitive

**Use ThreadShared (Shared State) when:**

- Multiple threads need to access and modify the same data
- You need mutual exclusion to prevent races
- Data has complex state that's hard to split into messages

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

## Core Principles

- **Focused primitives**: Only 4 core concurrency tools
- **Explicit locking**: Lock scope is always visible in code
- **Scoped access patterns**: Locks automatically released at scope end
- **No hidden costs**: Performance implications are clear
- **Full control**: Choose exactly when and how to synchronize
- **Zero-cost abstractions**: Compiles to efficient machine code

## Thread Safety Primitives

### `ThreadShared<T>` (`Arc<Mutex<T>>`)

**ThreadShared** provides thread-safe mutable shared state using atomic reference counting (Arc) and a mutex for
synchronization.

```razorforge
entity Counter {
    value: s32

    recipe increment() {
        me.value += 1
    }
}

let counter = Counter(value: 0)
let shared = counter.thread_share!()  # ThreadShared<Counter>
```

**Properties:**

- **Arc** (atomic reference counting) keeps data alive
- **Mutex** protects access to the data
- **Explicit locking** required to access contents

### Locking Syntax

Use `locking` to acquire exclusive access:

```razorforge
let shared = counter.thread_share!()

locking shared as c {
    c.value = 100
    c.increment()
    show(c.value)
}  # Lock automatically released
```

**What happens:**

1. `locking` acquires the mutex
2. `c` is a `Locked<Counter>` token with exclusive access
3. Lock is held for the entire block
4. Lock is **automatically released** at scope end

**Type:** Inside the block, `c` has type `Locked<Counter>`, which provides mutable access to the underlying `Counter`.

### Multiple Locking Blocks

```razorforge
let shared = counter.thread_share!()

locking shared as c {
    c.increment()
}  # Lock released

locking shared as c {
    c.increment()
}  # Lock acquired again
```

Each `locking` block acquires and releases the lock independently.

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

## Weak References: ThreadWatched<T>

**ThreadWatched** is a weak reference that doesn't keep the data alive. It provides symmetry with single-threaded
`Watched<T>`.

**Symmetry:**

- Single-threaded: `Shared<T>` (Rc) and `Watched<T>` (Weak)
- Multi-threaded: `ThreadShared<T>` (`Arc<Mutex>`) and `ThreadWatched<T>` (`Weak<Mutex>`)

```razorforge
let counter = Counter(value: 0)
let strong = counter.thread_share!()    # ThreadShared (strong reference)
let weak = counter.thread_watch!()      # ThreadWatched (weak reference)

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
    },
}
```

**Use cases:**

- Breaking reference cycles
- Caches that don't prevent cleanup
- Observer patterns without memory leaks

**Note:** ThreadWatched depends on ThreadShared—you can't have weak references without strong references to upgrade
from.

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
- `receive()` - Receive a message (returns `Option<T>`)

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
    let shared = counter.share!()  # Clone the Arc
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
    let receiver = rx.share!()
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
let logger1 = logger.share!()
let logger2 = logger.share!()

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

## Performance Considerations

| Operation                 | Cost                 | Notes         |
|---------------------------|----------------------|---------------|
| `thread_share!()`         | Arc allocation       | One-time cost |
| `share!()` (clone Arc)    | Atomic increment     | ~5ns          |
| `locking` (uncontended)   | Mutex lock/unlock    | ~15-30ns      |
| `locking` (contended)     | Block + context swap | Microseconds+ |
| `atomic.fetch_add()`      | Lock-free            | ~5-10 cycles  |
| Channel send (unbuffered) | Synchronization      | ~100ns        |
| Channel send (buffered)   | Queue operation      | ~20-50ns      |

**Optimization tips:**

1. Batch operations in single `locking` block
2. Keep critical sections short
3. Use atomics for simple counters
4. Prefer message passing for complex workflows
5. Avoid lock contention (partition data if possible)

## Advanced Primitives (Libraries)

RazorForge's core provides only the 4 essential primitives. More advanced concurrency tools can be built as libraries:

### ThreadSharedRead<T> and ThreadWatchedRead<T> (Reader-Writer Lock)

For read-heavy workloads, libraries can provide ThreadSharedRead (multiple concurrent readers, single writer) with weak reference support:

```razorforge
# Example library usage (not in core)
import concurrency/thread_shared_read

let cache = config.thread_shared_read!()  # ThreadSharedRead<Config>

# Multiple readers (concurrent!)
viewing cache as r { show(r.value) }  # Shared read lock
viewing cache as r { show(r.value) }  # Both can run at the same time!

# Single writer (exclusive)
locking cache as w { w.value = 100 }  # Exclusive write lock

# Weak references for cycle breaking
let weak = config.thread_watched_read!()  # ThreadWatchedRead<Config>

drop(cache)  # Last strong reference gone

when weak.try_upgrade() {
    is None => {
        show("Cache was deallocated")
    },
    else trs => {
        viewing trs as r {
            show(r.value)
        }
    },
}
```

**Implementation:**
- ThreadSharedRead<T> = Arc + RwLock (strong reference, thread-safe, and read-optimized)
- ThreadWatchedRead<T> = Weak<RwLock<T>> (weak reference, doesn't prevent deallocation)

**When to use:**
- Read-heavy workloads (90% reads, 10% writes)
- Caches, configuration, lookup tables
- Multiple threads frequently reading the same data
- Need weak references to break cycles in read-heavy structures

**Why not in core:** Most cases are better served by Channel or ThreadShared. RwLock adds complexity and overhead that's only worth it for specific read-heavy scenarios.

### ThreadSignalCaster (Condition Variables)

For producer-consumer patterns with efficient waiting:

```razorforge
# Example library usage (not in core)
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

**Why not in core:** Channel solves most message-passing needs more safely. ThreadSignalCaster is for performance-critical scenarios where you need fine-grained control over waiting and signaling.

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
    }
    else guard => { /* Normal access */ },
}
```

## Summary

RazorForge's concurrency model provides **exactly 4 primitives**:

1. **Atomic<T>** — Lock-free operations
2. **ThreadShared<T>** — Shared mutable state (strong reference)
3. **ThreadWatched<T>** — Weak references (depends on ThreadShared)
4. **Channel<T>** — Message passing

**Benefits:**

✅ **Focused** - Only 4 primitives to learn, not overwhelming
✅ **Explicit control** - Lock scope is always visible
✅ **Scoped safety** - Automatic unlock prevents leaks
✅ **Zero-cost abstractions** - Compiles to efficient code
✅ **Predictable** - No hidden overhead or surprises
✅ **Extensible** - Build RwLock, CondVar, etc. in libraries if needed

**Core pattern:**

```razorforge
# 1. Create thread-safe reference
let shared = data.thread_share!()

# 2. Lock to access
locking shared as s {
    s.mutate()
}

# 3. Lock released automatically
```

**The philosophy:** Provide the essential building blocks. Everything else is a library.

For systems programming where performance and control matter, RazorForge's focused model provides what you need without
overwhelming you with choices.
