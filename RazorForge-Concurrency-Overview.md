# RazorForge Concurrency Model - Overview

## Navigation

- **[Overview](RazorForge-Concurrency-Overview.md)** (You are here)
- [Shared Types & Locking](RazorForge-Concurrency-Shared.md)
- [Atomic & Channels](RazorForge-Concurrency-Primitives.md)
- [Patterns & Best Practices](RazorForge-Concurrency-Patterns.md)

---

## Overview

This document covers **multithreaded concurrency** in RazorForge. For single-threaded memory management,
see [RazorForge Memory Model](RazorForge-Memory-Model).

**Core Multi-threaded Types (3 types + syntax + 1 lock-free):**

**Thread-safe wrapper:**

- **`Shared<T, Policy>`**: Thread-safe reference counting with configurable locking policy (Arc+Lock)

**Thread-safe runtime locks:**

- **`Inspected<T>`**: Thread-safe shared read access (from `inspecting` on `Shared<T, Policy>`)
- **`Seized<T>`**: Thread-safe exclusive access (from `seizing` on `Shared<T, Policy>`)

**Weak references:**

- **`Tracked<Shared<T, Policy>>`**: Weak references to Shared (multi-threaded)

**Lock-free:**

- **`Atomic<T>`**: Lock-free atomic operations

**Parser syntax**: `inspecting`, `seizing`

**Locking Policies:**

- **`Mutex`**: Uses Mutex (Arc+Mutex)—only exclusive locking
- **`MultiReadLock`**: Uses RwLock (Arc+RwLock)—supports both exclusive and shared locking
- **`RejectEdit`**: Immutable (Arc only)—no locking, read-only access

**Standard Library (2 types):**

- **`Channel<T>`**: Message passing between threads
- **`SignalCaster`**: Condition variables

---

## Table of Contents

**1. Basic Rules** (This document)

- [Core Principles](#core-principles)
- [Data Race Prevention Strategies](#data-race-prevention-strategies)
- [Quick Reference](#quick-reference)
- [Choosing the Right Primitive](#choosing-the-right-primitive)

**2. Shared<T, Policy>** → [RazorForge-Concurrency-Shared.md](RazorForge-Concurrency-Shared.md)

- Lock Syntax for Shared
- Advanced Lock Acquisition
- Thread Safety Primitives
- Weak References: Tracked
- Downgrading Seized to Inspected
- Iteration and Iterator Permissions (Multi-threaded)

**3. Atomic<T> & Channels** → [RazorForge-Concurrency-Primitives.md](RazorForge-Concurrency-Primitives.md)

- Atomic Operations
- Channels (Message Passing)
- SignalCaster

**4. Patterns & Best Practices** → [RazorForge-Concurrency-Patterns.md](RazorForge-Concurrency-Patterns.md)

- Spawning Threads
- Common Patterns
- Best Practices
- Performance Considerations
- Error Handling
- Comparison with Suflae
- Summary

**Related Documentation:**

- [RazorForge Advanced Locking](RazorForge-Advanced-Locking) - Fallible lock acquisition, timeouts, poison recovery
- [RazorForge Design Philosophy](RazorForge-Design-Philosophy#concurrency-razorforge-vs-suflae) - RazorForge vs Suflae
  concurrency
- [RazorForge Memory Model](RazorForge-Memory-Model) - Single-threaded memory management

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

- `Shared<T, Mutex>` with `seizing` (exclusive access)
- `Shared<T, MultiReadLock>` with `seizing` (write) and `inspecting` (read)

**How it prevents data races:**

- **Mutex policy:** Only one thread can hold the lock at a time (exclusive access)
- **MultiReadLock policy:** Either one writer OR multiple readers (never both simultaneously)
- Compiler enforces lock acquisition before access
- Automatic lock release at scope end prevents accidental holding

**Example:**

```razorforge
let shared = counter.share(policy: MultiReadLock)

# Multiple readers can access concurrently
inspecting shared as r1 {
    show(r1.value)  # Safe: read-only
}

inspecting shared as r2 {
    show(r2.value)  # Safe: concurrent reads allowed
}

# Writer has exclusive access
seizing shared as w {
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

- `SignalCaster` (condition variables) with `wait`, `notify_one`, `notify_all`

**How it prevents data races:**

- **Coordinated access:** Threads wait for safe access conditions
- `wait()` atomically releases lock and puts thread to sleep
- `notify_one()/notify_all()` wakes waiting threads
- Woken threads re-acquire lock before accessing data
- Prevents busy-waiting and ensures synchronized state transitions

**Example:**

```razorforge
let caster = SignalCaster()
let queue = Queue().share(policy: Mutex)

# Consumer: Wait for data
seizing queue as q {
    while q.is_empty() {
        caster.wait(q)  # Atomically: release lock → sleep → re-acquire on wake
    }
    let item = q.pop()  # Safe: we hold lock and queue is non-empty
}

# Producer: Signal when data is ready
seizing queue as q {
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

### Understanding Seized vs Inspected

**The naming parallels single-threaded memory management:**

| Single-threaded | Multi-threaded | Aliasing            | Mutability  |
|-----------------|----------------|---------------------|-------------|
| `Hijacked<T>`   | `Seized<T>`    | ❌ Unique (no alias) | ✅ Mutable   |
| `Viewed<T>`     | `Inspected<T>` | ✅ Copyable (alias)  | ❌ Read-only |

**`Seized<T>` is unique and cannot be aliased:**

```razorforge
let shared = data.share(policy: Mutex)

seizing shared as ts {
    # The token 'ts' is unique - you CANNOT copy or alias it
    # let ts2 = ts  # ERROR: cannot copy Seized
    # compare(ts, ts)  # ERROR: cannot pass Seized twice (it's unique)

    ts.value = 100  # Exclusive mutable access
}
```

**Why "Seized"?** Just like single-threaded `Hijacked<T>`, it represents **exclusive ownership** of the data.
You've "seized" exclusive access—no one else can read or write while you hold this token. The token is unique (
non-copyable) because mutable access cannot be aliased.

**`Inspected<T>` is copyable and allows aliasing:**

```razorforge
let shared = data.share(policy: MultiReadLock)

inspecting shared as tw {
    # The token 'tw' is copyable - you can pass it to functions or alias it
    let tw2 = tw  # ✅ Alias the token
    compare(tw, tw)  # ✅ Pass the same token multiple times
    process_readonly(tw)
}
```

**Why this works:** The `Inspected<T>` token is just a read-only view that can be copied. Since it only allows
immutable access, aliasing is safe—you're just creating multiple read-only references to the same data.

**Multiple threads can also acquire read locks concurrently:**

```razorforge
let shared = data.share(policy: MultiReadLock)

# Multiple threads can hold read locks simultaneously
# Thread 1
inspecting shared as r1 { show(r1.value) }

# Thread 2 (concurrent!)
inspecting shared as r2 { show(r2.value) }
```

The RwLock allows multiple readers to hold locks at the same time, preventing writers from accessing the data.

**When to prefer alternatives:**

While read locks are safe and efficient, consider these patterns for specific scenarios:

- **Message passing for snapshots:**

```razorforge
let (tx, rx) = Channel<Snapshot>()

seizing data as d {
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

- **`inspecting`**: True shared access, token is copyable/aliasable within the lock scope, lock overhead (~10-20ns
  per acquisition)
- **Message passing**: No locks, but creates data copies
- **Atomics**: Lock-free, but only for simple types

**Key insight:** The `Inspected<T>` token doesn't need special "reading tokens" because the token itself is
already
copyable. You can pass it around, alias it, and use it multiple times within the same lock scope—it's just a read-only
reference, so aliasing is inherently safe.

Choose based on your access patterns and performance requirements.

## Quick Reference

```razorforge
# Core - Multi-threaded with Mutex (default)
let ts = data.share()                  # Shared<T, Mutex> (Mutex is default)
let ts = data.share(policy: Mutex)     # Explicit Mutex policy
seizing ts as s { s.value = 100 }       # Seized<T> - exclusive only

# Core - Multi-threaded with MultiReadLock (RwLock)
let tsr = data.share(policy: MultiReadLock) # Shared<T, MultiReadLock>
seizing tsr as s { s.value = 100 }            # Seized<T> - exclusive (write)
inspecting tsr as w { show(w.value) }         # Inspected<T> - shared (read)

# Core - Multi-threaded immutable (RejectEdit)
let immut = config.share(policy: RejectEdit)  # Shared<T, RejectEdit>
show(immut.value)                              # Direct access, no locks!

# Weak references (unified)
let tw = ts.track()                    # Tracked<Shared<T, Mutex>>

# Core - Lock-free
let counter = Atomic(0)                 # Atomic<T>
counter.fetch_add(1)

# Stdlib - Message Passing
let (tx, rx) = Channel<Message>()       # Channel<T>
tx.send(msg)
rx.receive()
```

## Choosing the Right Primitive

**Use Shared with RejectEdit when:**

- Data is truly immutable (configuration, constants)
- Multiple threads only need to read
- You want zero lock overhead
- Perfect for read-only shared state

**Use Shared with Mutex when:**

- Multiple threads need to access and modify the same data
- Write-heavy workload (mostly mutations)
- Simplest and fastest for exclusive access
- You don't need concurrent reads

**Use Shared with MultiReadLock when:**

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

**Use Tracked (Weak References) when:**

- Breaking reference cycles in shared data structures
- Implementing caches that don't prevent cleanup
- Observer patterns without memory leaks

---

## See Also

- [Shared Types & Locking](RazorForge-Concurrency-Shared.md) - `Shared<T, Policy>` locking and iteration
- [Atomic & Channels](RazorForge-Concurrency-Primitives.md) - `Atomic<T>`, `Channel<T>`, `SignalCaster`
- [Patterns & Best Practices](RazorForge-Concurrency-Patterns.md) - Common patterns, performance, error handling
- [RazorForge Advanced Locking](RazorForge-Advanced-Locking) - Fallible lock acquisition and timeouts
- [RazorForge Memory Model](RazorForge-Memory-Model) - Single-threaded memory management
