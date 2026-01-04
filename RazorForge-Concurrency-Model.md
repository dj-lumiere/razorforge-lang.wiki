# RazorForge Concurrency Model

> **Multi-threaded concurrency in RazorForge.** For single-threaded memory management,
> see [RazorForge Memory Model](RazorForge-Memory-Model.md).

---

## Quick Navigation

This concurrency documentation is organized into three main sections:

### 1. **Concurrency Model** (You are here)

**Topics covered:**

- Core concurrency principles
- Data race prevention strategies (4 complementary approaches)
- Lock policies (Mutex, MultiReadLock, RejectEdit)
- Quick reference guide
- Choosing the right primitive
- Understanding `Seized` vs `Inspected`

**Start here for an overview of RazorForge concurrency.**

---

### 2. [Shared Types & Locking](RazorForge-Concurrency-Shared.md)

**Topics covered:**

- `Shared<T, P>` - Thread-safe reference counting
- Lock syntax: `seizing`, `inspecting`, `viewing`
- Advanced lock acquisition (timeouts, fallible locks)
- Weak references with `Tracked<T>`
- Downgrading `Seized` to `Inspected`
- Multi-threaded iteration and permissions

**Read this for deep understanding of `Shared<T, P>` and locking.**

---

### 3. [Atomic & Channels](RazorForge-Concurrency-Primitives.md)

**Topics covered:**

- `Atomic<T>` - Lock-free atomic operations
- `Channel<T>` - Message passing between threads
- `SignalCaster` - Condition variables for thread synchronization

**Read this for lock-free operations and message passing patterns.**

---

### 4. [Patterns & Best Practices](RazorForge-Concurrency-Patterns.md)

**Topics covered:**

- Spawning threads
- Common patterns (worker pools, caches, services)
- Best practices for concurrent programming
- Performance considerations and optimization tips
- Error handling (poison recovery)
- Comparison with Suflae's actor model
- Complete summary

**Read this for practical patterns and best practices.**

---

## Overview

**Core Multi-threaded Types:**

**Thread-safe wrapper:**

- **`Shared<T, P>`**: Thread-safe reference counting with lock policy `P` (Arc+Lock)

**Thread-safe runtime locks:**

- **`Inspected<T>`**: Thread-safe shared read access (from `inspecting`)
- **`Seized<T>`**: Thread-safe exclusive access (from `seizing`)

**Weak references:**

- **`Tracked<T, P>`**: Weak references to `Shared<T, P>`

**Lock-free:**

- **`Atomic<T>`**: Lock-free atomic operations

**Parser syntax:** `inspecting`, `seizing`, `viewing`

**Locking Policies** (see [Lock Policies](RazorForge-Lock-Policies.md)):

- **`Mutex`**: Exclusive locking only (~15-30ns)
- **`MultiReadLock`**: Read-write lock with concurrent reads (~10-35ns)
- **`RejectEdit`**: Immutable, no locking (zero overhead)

**Standard Library:**

- **`Channel<T>`**: Message passing between threads
- **`SignalCaster`**: Condition variables

---

## Core Principles

- **Explicit locking**: Lock scope is always visible in code
- **Scoped access patterns**: Locks automatically released at scope end
- **No hidden costs**: Performance implications are clear
- **Full control**: Choose exactly when and how to synchronize
- **Zero-cost abstractions**: Compiles to efficient machine code
- **Data race prevention**: Four complementary strategies ensure thread safety

---

## Lock Policies

RazorForge uses **lock policies** to control synchronization behavior. The policy type parameter `P` in `Shared<T, P>`
determines how concurrent access is managed.

All policies implement the marker `protocol LockPolicy` for compile-time type safety with zero runtime overhead.

### The Three Policies

#### 1. **Mutex** - Exclusive Locking

**Purpose:** Mutual exclusion - only one thread can access at a time.

**Usage:**

```razorforge
let shared = counter.share<Mutex>()  # Shared<Counter, Mutex>

seizing shared as s {
    s.increment()  # Exclusive access
}
```

**Performance:** ~15-30ns lock acquisition (uncontended)

**Best for:** Write-heavy workloads, simple exclusive access

---

#### 2. **MultiReadLock** - Read-Write Lock

**Purpose:** Allows multiple concurrent readers OR one exclusive writer.

**Usage:**

```razorforge
let shared = config.share<MultiReadLock>()  # Shared<Config, MultiReadLock>

# Multiple readers can access concurrently
inspecting shared as r {
    show(r.setting)  # Shared read access
}

# Exclusive writer
seizing shared as w {
    w.setting = new_value  # Exclusive write access
}
```

**Performance:**

- Read lock: ~10-20ns
- Write lock: ~20-35ns

**Best for:** Read-heavy workloads (>80% reads)

---

#### 3. **RejectEdit** - Immutable (No Locking)

**Purpose:** Immutable data that never changes after creation.

**Usage:**

```razorforge
let shared = config.share<RejectEdit>()  # Shared<Config, RejectEdit>

show(shared.setting)  # Direct access - zero overhead!
```

**Performance:** 0ns - no locking overhead

**Best for:** Configuration, constants, read-only data

---

**For complete details on lock policies, see [RazorForge Lock Policies](RazorForge-Lock-Policies.md).**

---

## Data Race Prevention Strategies

Data races lead to undefined behavior, corruption, and security vulnerabilities. RazorForge prevents data races through
**four complementary strategies**, ensuring **no more than one writer OR multiple coordinated readers** can access data
simultaneously.

### The Four Strategies

#### 1. **Mutual Exclusion** (Lock-based)

**Approach:** Explicit locks control access to shared data.

**Primitives:**

- `Shared<T, Mutex>` with `seizing` (exclusive access)
- `Shared<T, MultiReadLock>` with `seizing` (write) and `inspecting` (read)

**How it prevents data races:**

- **Mutex:** Only one thread can hold the lock at a time
- **MultiReadLock:** Either one writer OR multiple readers (never both)
- Compiler enforces lock acquisition before access
- Automatic lock release at scope end

**Example:**

```razorforge
let shared = counter.share<MultiReadLock>()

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

- `Atomic<T>` with `fetch_add`, `compare_exchange`, `store`, `load`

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

**Approach:** Data is never shared. Ownership is transferred between threads via channels.

**Primitives:**

- `Channel<T>` with `Sender<T>` and `Receiver<T>`

**How it prevents data races:**

- **Ownership semantics:** Only one thread owns data at a time
- Sending transfers ownership from sender to receiver (invalidates source)
- No shared mutable state
- Type system enforces "no aliasing" across thread boundaries

**Example:**

```razorforge
let (tx, rx) = Channel<Data>()

# Thread 1: Send data (transfers ownership)
let data = Data(value: 42)
tx.send(data)  # Ownership transferred, data becomes deadref
# data is no longer accessible here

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

**Approach:** Threads wait for specific conditions and are awakened when met.

**Primitives:**

- `SignalCaster` (condition variables) with `wait`, `notify_one`, `notify_all`

**How it prevents data races:**

- Threads wait for safe access conditions
- `wait()` atomically releases lock and sleeps
- `cast_one()/cast_all()` wakes waiting threads
- Woken threads re-acquire lock before accessing data
- Prevents busy-waiting and ensures synchronized state transitions

**Example:**

```razorforge
let caster = SignalCaster()
let queue = Deque<Task>().share<Mutex>()

# Consumer: Wait for data
seizing queue as q {
    while q.is_empty() {
        caster.wait(q)  # Atomically: release → sleep → re-acquire
    }
    let item = q.remove_first!()  # Safe: we hold lock and queue is non-empty
}

# Producer: Signal when data is ready
seizing queue as q {
    q.add_last(item)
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

## Understanding Seized vs Inspected

**The naming parallels single-threaded memory management:**

| Single-threaded | Multi-threaded | Aliasing            | Mutability  |
|-----------------|----------------|---------------------|-------------|
| `Hijacked<T>`   | `Seized<T>`    | ❌ Unique (no alias) | ✅ Mutable   |
| `Viewed<T>`     | `Inspected<T>` | ✅ Copyable (alias)  | ❌ Read-only |

### Seized<T> is Unique

**`Seized<T>` cannot be aliased:**

```razorforge
let shared = data.share<Mutex>()

seizing shared as ts {
    # The token 'ts' is unique - cannot copy or alias
    # let ts2 = ts  # ERROR: cannot copy Seized
    # compare(ts, ts)  # ERROR: cannot pass Seized twice

    ts.value = 100  # Exclusive mutable access
}
```

**Why "Seized"?** Like `Hijacked<T>`, it represents **exclusive ownership**. You've "seized" exclusive access—no one
else can read or write while you hold this token. The token is unique (non-copyable) because mutable access cannot be
aliased.

### Inspected<T> is Copyable

**`Inspected<T>` allows aliasing:**

```razorforge
let shared = data.share<MultiReadLock>()

inspecting shared as tw {
    # The token 'tw' is copyable
    let tw2 = tw  # ✅ Alias the token
    compare(tw, tw)  # ✅ Pass the same token multiple times
    process_readonly(tw)
}
```

**Why this works:** `Inspected<T>` is just a read-only view. Since it only allows immutable access, aliasing is
safe—multiple read-only references to the same data.

### Multiple Concurrent Readers

```razorforge
let shared = data.share<MultiReadLock>()

# Multiple threads can hold read locks simultaneously
# Thread 1
inspecting shared as r1 {
    show(r1.value)
}

# Thread 2 (concurrent!)
inspecting shared as r2 {
    show(r2.value)
}
```

The RwLock allows multiple readers to hold locks at the same time, preventing writers from accessing the data.

---

## Quick Reference

```razorforge
# Multi-threaded with Mutex
let shared = counter.share<Mutex>()           # Shared<Counter, Mutex>
seizing shared as s {
    s.increment()                             # Seized<T> - exclusive
}

# Multi-threaded with MultiReadLock
let shared = config.share<MultiReadLock>()    # Shared<Config, MultiReadLock>
inspecting shared as r {
    show(r.value)                             # Inspected<T> - shared read
}
seizing shared as w {
    w.value = 100                             # Seized<T> - exclusive write
}

# Multi-threaded immutable (RejectEdit)
let shared = config.share<RejectEdit>()       # Shared<Config, RejectEdit>
show(shared.value)                            # Direct access, no locks!

# Weak references
let weak = shared.track()                     # Tracked<T, P>

# Lock-free
let counter = Atomic(0)                       # Atomic<T>
counter.fetch_add(1)

# Message passing
let (tx, rx) = Channel<Message>()
tx.send(msg)
rx.receive()
```

---

## Choosing the Right Primitive

**Use Shared<T, Mutex> when:**

- Multiple threads need to access and modify the same data
- Write-heavy workload (mostly mutations)
- Simplest and fastest for exclusive access
- You don't need concurrent reads

**Use Shared<T, MultiReadLock> when:**

- Multiple threads need to access and modify the same data
- Read-heavy workload (>80% reads)
- Multiple threads need to read concurrently
- Willing to pay slight overhead for read flexibility

**Use Channel (Message Passing) when:**

- Threads communicate but don't share state
- You can pass ownership of data between threads
- You want clearer data flow and easier reasoning

**Use Shared<T, RejectEdit> when:**

- Data is truly immutable (configuration, constants)
- Multiple threads only need to read
- You want zero lock overhead

**Use Atomic (Lock-Free) when:**

- Simple counters, flags, or reference counts
- Performance-critical code with high contention
- Building lock-free data structures (expert level)

**Use Tracked (Weak References) when:**

- Breaking reference cycles in shared data structures
- Implementing caches that don't prevent cleanup
- Observer patterns without memory leaks

---

## Related Documentation

- [RazorForge Lock Policies](RazorForge-Lock-Policies.md) - Complete guide to Mutex, MultiReadLock, and RejectEdit
- [Shared Types & Locking](RazorForge-Concurrency-Shared.md) - `Shared<T, P>` locking and iteration
- [Atomic & Channels](RazorForge-Concurrency-Primitives.md) - `Atomic<T>`, `Channel<T>`, `SignalCaster`
- [Patterns & Best Practices](RazorForge-Concurrency-Patterns.md) - Common patterns, performance, error handling
- [RazorForge Advanced Locking](RazorForge-Advanced-Locking.md) - Fallible lock acquisition and timeouts
- [RazorForge Memory Model](RazorForge-Memory-Model.md) - Single-threaded memory management
- [RazorForge Design Philosophy](RazorForge-Design-Philosophy.md) - RazorForge vs Suflae concurrency

---

**For single-threaded programming**, see [RazorForge Memory Model](RazorForge-Memory-Model.md).
