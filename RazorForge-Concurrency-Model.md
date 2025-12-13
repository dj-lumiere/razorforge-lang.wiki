# RazorForge Concurrency Model (Multi-threaded)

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

- [Core Principles](#core-principles)
- [Data Race Prevention Strategies](#data-race-prevention-strategies)
- [Quick Reference](#quick-reference)
- [Choosing the Right Primitive](#choosing-the-right-primitive)
- [Lock Syntax for Shared](#lock-syntax-for-shared)
- [Fallible Lock Acquisition](#fallible-lock-acquisition)
- [Thread Safety Primitives](#thread-safety-primitives)
- [Weak References: Tracked](#weak-references-trackedt)
- [Downgrading Seized to Inspected](#downgrading-seized-to-inspected)
- [Iteration and Iterator Permissions (Multi-threaded)](#iteration-and-iterator-permissions-multi-threaded)
- [Atomic Operations](#atomic-operations)
- [Channels (Message Passing)](#channels-message-passing)
- [Spawning Threads](#spawning-threads)
- [Common Patterns](#common-patterns)
- [Additional Standard Library Primitives](#additional-standard-library-primitives)
- [Best Practices](#best-practices)
- [Performance Considerations](#performance-considerations)
- [Error Handling](#error-handling)
- [Comparison with Suflae](#comparison-with-suflae)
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

## Lock Syntax for Shared

`Shared<T, Policy>` provides different locking modes based on the policy:

### Locking Policy Choice

```razorforge
# Default: Mutex policy (exclusive only)
let default_data = data.share()  # Uses Mutex by default

# Explicit Mutex policy
let mutex_data = data.share(policy: Mutex)

# MultiReadLock policy (RwLock) - supports concurrent reads
let rwlock_data = data.share(policy: MultiReadLock)

# RejectEdit policy - immutable, no locks
let immutable_data = data.share(policy: RejectEdit)
```

**Policy determines internal implementation:**

- `Mutex` → `Arc<Mutex<T>>` (~15-30ns for locks) — **Default policy**
- `MultiReadLock` → `Arc<RwLock<T>>` (~10-20ns for read, ~20-35ns for write)
- `RejectEdit` → `Arc<T>` (no locks, zero overhead for reads)

### `seizing` — Exclusive Lock

**Syntax:** `seizing <shared> as <handle> { ... }`

**Works with both policies:**

```razorforge
# With Mutex (Mutex)
let ts = counter.share(policy: Mutex)
seizing ts as c {
    c.value = 100
    c.increment()
}  # Mutex lock released

# With MultiReadLock (RwLock)
let tsr = counter.share(policy: MultiReadLock)
seizing tsr as c {
    c.value = 100
    c.increment()
}  # Write lock released
```

**What happens:**

1. Acquires **exclusive lock** (Mutex for Mutex, Write lock for MultiReadLock)
2. `c` is a `Seized<Counter>` token with mutable access
3. Lock is held for the entire block
4. Lock is **automatically released** at scope end

**Type:** `Seized<T>` - exclusive mutable access

### `inspecting` — Shared Read Lock (MultiReadLock only)

**Syntax:** `inspecting <shared> as <handle> { ... }`

**Only works with MultiReadLock policy:**

```razorforge
# ✅ WORKS - MultiReadLock policy
let tsr = counter.share(policy: MultiReadLock)
inspecting tsr as r {
    show(r.value)
    let copy = r.value
}  # Read lock released

# ❌ ERROR - Mutex policy doesn't support inspecting
let ts = counter.share(policy: Mutex)
inspecting ts as r { ... }  # COMPILE ERROR
```

**What happens:**

1. Acquires **read lock** (shared — multiple concurrent readers allowed)
2. `r` is an `Inspected<Counter>` token with read-only access
3. Lock is held for the entire block
4. Lock is **automatically released** at scope end

**Type:** `Inspected<T>` - shared read-only access

**Key benefit:** Multiple threads can hold read locks simultaneously!

```razorforge
let shared = data.share(policy: MultiReadLock)

# Thread 1
inspecting shared as r1 {
    show(r1.value)  # Can read
}

# Thread 2 (concurrent!)
inspecting shared as r2 {
    show(r2.value)  # Can also read at the same time!
}
```

### `viewing` — Direct Access (RejectEdit only)

**Syntax:** `viewing <shared> as <handle> { ... }` or direct field access

**Only works with RejectEdit policy:**

```razorforge
# ✅ WORKS - RejectEdit policy (immutable)
let config = data.share(policy: RejectEdit)

# Option 1: Use viewing (no lock acquired, just Arc deref)
viewing config as v {
    show(v.value)
}

# Option 2: Direct access (no scoping needed)
show(config.value)  # Direct field access, no locks!
```

**What happens:**

1. No locks acquired (RejectEdit = Arc without mutex)
2. `v` or direct access is read-only (immutable)
3. Zero overhead - same as raw Arc deref
4. Perfect for configuration, constants, read-only data

**Type:** Direct access or `Viewed<T>` - immutable, no locks

### When to Use Each

**With Mutex policy:**

- **`seizing`**: exclusive access (mutex)

**With MultiReadLock policy:**

- **`seizing`**: Exclusive write access
- **`inspecting`**: Shared read access (multiple threads can read concurrently)

**With RejectEdit policy:**

- **`viewing`** or **direct access**: Immutable, no locks, zero overhead
- ❌ Cannot use `seizing` or `inspecting` (compile error - immutable!)

**Works on:**

- `Shared<T, Policy>`

**Does NOT work on:**

- `Retained<T>`: Single-threaded only

---

## Fallible Lock Acquisition

While `seizing` and `inspecting` syntax blocks until the lock is acquired (and panics on poison), RazorForge provides *
*fallible lock acquisition methods** for scenarios where you need more control over timeouts, non-blocking attempts, or
explicit poison handling.

### Three Ways to Acquire a Lock

RazorForge provides a three-tier API for lock acquisition, offering progressive complexity:

| Method                              | Return Type                                  | Behavior                                                          | Use Case                      |
|-------------------------------------|----------------------------------------------|-------------------------------------------------------------------|-------------------------------|
| `seizing` / `inspecting`            | Direct scope                                 | Blocks until acquired, panics on poison                           | Happy path, expect success    |
| `try_seize()` / `try_inspect()`     | `Maybe<Seized<T>>` / `Maybe<Inspected<T>>`   | Non-blocking with optional timeout, returns `None` on ANY failure | Quick availability check      |
| `check_seize()` / `check_inspect()` | `Result<Seized<T>>` / `Result<Inspected<T>>` | Non-blocking with optional timeout, discriminates error types     | Full control, poison recovery |

All three methods produce **scope-bound tokens** that cannot escape their scope, ensuring locks are released
automatically.

### `try_seize()` / `try_inspect()` — Simple Fallible Acquisition

**Returns:** `Maybe<Seized<T>>` or `Maybe<Inspected<T>>`

**Behavior:**

- Returns `None` if lock cannot be acquired (busy, poisoned, timed out, or any other error)
- Does not discriminate between error types
- Use when you only care "did I get it or not?"

**Syntax:**

```razorforge
# Without timeout - immediate try
when shared.try_seize() {
    is None => {
        show("Lock is busy or unavailable")
        return
    },
    else seized => {
        # seized is Seized<T> - scope-bound to this block
        seized.value = 100
    }  # Lock released automatically
}

# With timeout - wait up to specified duration
when shared.try_seize(timeout: 1000ms) {
    is None => {
        show("Could not acquire lock within 1 second")
        return
    },
    else seized => {
        seized.value = 100
    }  # Lock released
}

# Same for try_inspect (MultiReadLock only)
when shared.try_inspect(timeout: 500ms) {
    is None => return,
    else inspected => {
        show(inspected.value)
    }  # Read lock released
}
```

**Properties:**

- ✅ **Idiomatic unhappy-path-first** - Check for `None` before `else`
- ✅ **Scope-bound token** - `seized`/`inspected` cannot escape the `else` block
- ✅ **Automatic unlock** - Lock released when block ends
- ✅ **Simple error handling** - All failures become `None`
- ⚠️ **No poison discrimination** - Cannot distinguish between busy and poisoned

**When to use:**

- Quick "is the lock available?" checks
- Don't care about the specific failure reason
- Want simple binary success/failure handling
- Implementing retry loops or fallback logic

### `check_seize()` / `check_inspect()` — Full Error Control

**Returns:** `Result<Seized<T>>` or `Result<Inspected<T>>`

**Behavior:**

- Returns `token` on success
- Returns `LockError` with specific error type on failure
- Allows explicit handling of poison, timeout, and other errors
- Use when you need to discriminate between error types or recover from poison

**Error types:**

```razorforge
variant LockError {
    TimeoutError,                   # Lock acquisition timed out
    PoisonedLockError(PoisonInfo),  # Lock was poisoned by panic in another thread
    # Other platform-specific errors...
}

# Poison type allows recovery
record PoisonInfo {
    routine inner_guard() -> Seized<T>  # Extract the guard despite poison
}
```

**Syntax:**

```razorforge
# With full error discrimination
when shared.check_seize(timeout: 1000ms) {
    is TimeoutError error => {
        show("Timed out waiting for lock")
        return
    },
    is PoisonedLockError poison => {
        show("Lock was poisoned, recovering...")
        # Can recover and access data despite poison
        let seized = poison.inner_guard()
        seized.value = 100  # Fix corrupted state
        return
    },
    else seized => {
        # seized is Seized<T> - successful acquisition
        seized.value = 100
    }  # Lock released
}

# Handle all errors together
when shared.check_seize(timeout: 1000ms) {
    is Error err => {
        show("Failed to acquire lock: {err.message}")
        return
    },
    else seized => {
        seized.value = 100
    }
}

# Immediate try without timeout
when shared.check_seize() {
    is Error err => return,
    else seized => {
        seized.value = 100
    }
}

# Same for check_inspect (MultiReadLock only)
when shared.check_inspect(timeout: 500ms) {
    is Error err => {
        show("Cannot read: {err}")
        return
    },
    else inspected => {
        show(inspected.value)
    }
}
```

**Properties:**

- ✅ **Full error discrimination** – Know exactly why acquisition failed
- ✅ **Poison recovery** – Can access data despite poisoned lock
- ✅ **Scope-bound token** – Cannot escape the `else` block
- ✅ **Automatic unlock** – Lock released when block ends
- ✅ **Configurable timeout** – Specify how long to wait

**When to use:**

- Need to distinguish between timeout and poison
- Want to recover from poisoned locks
- Building robust systems that handle panics gracefully
- Debugging or logging specific lock failures

### Scope-Bound Semantics

**Critical:** `Seized<T>` and `Inspected<T>` are **scope-bound tokens** just like `Hijacked<T>` and `Viewed<T>` in
single-threaded code.

```razorforge
when shared.try_seize() {
    is None => return,
    else seized => {
        # seized is Seized<T> - scope-bound

        seized.value = 100        # ✅ OK: Use in this scope
        process_data(seized)      # ✅ OK: Pass to function (borrow)

        let stored = seized       # ❌ ERROR: Cannot move scope-bound token
        return seized             # ❌ ERROR: Cannot return scope-bound token

        # seized.retain()         # ❌ ERROR: Cannot convert to Retained
        # seized.share()          # ❌ ERROR: Cannot convert to Shared
    }  # seized dropped here, lock released automatically
}

# Lock is guaranteed to be released here
```

This ensures:

- ✅ Locks cannot be held indefinitely
- ✅ Lock lifetime is explicit and visible
- ✅ No accidental lock leaks
- ✅ Consistent with single-threaded scoped access patterns

### Comparison: Three Tiers

```razorforge
# TIER 1: Simple blocking - for happy path
seizing shared as s {
    s.value = 100
}  # Blocks until acquired, panics on poison

# TIER 2: Simple fallible - binary success/fail
when shared.try_seize(timeout: 1000ms) {
    is None => return  # Any failure
    else s => {
        s.value = 100
    }
}

# TIER 3: Full control - error discrimination
when shared.check_seize(timeout: 1000ms) {
    is TimeoutError => {
        show("Timed out")
        return
    },
    is PoisonedError poison => {
        # Recover from poison
        let s = poison.inner_guard()
        s.value = 100
        return
    },
    else s => {
        s.value = 100
    }
}
```

### Lock Lifetime Visualization

```razorforge
# Lock NOT held
when shared.try_seize(timeout: 1000ms) {
    is None => {
        # Lock NOT held - acquisition failed
        do_fallback_work()
        return
    }
    else seized => {
        # ← Lock ACQUIRED here (start of else block)
        seized.value = 100
        do_work(seized)
        seized.value = 200
        # Lock HELD for entire else block
    }  # ← Lock RELEASED here (end of else block)
}
# Lock NOT held - definitely released
```

### Idiomatic Patterns

**Pattern 1: Retry with exponential backoff**

```razorforge
let delay = 10ms
for attempt in 0 to 5 {
    when shared.try_seize() {
        is None => {
            show("Attempt {attempt} failed, retrying in {delay}...")
            sleep(delay)
            delay = delay * 2
        },
        else seized => {
            seized.value = 100
            return  # Success!
        }
    }
}
show("Failed after 5 attempts")
```

**Pattern 2: Fallback to alternative action**

```razorforge
when cache.try_seize(timeout: 100ms) {
    is None => {
        # Cache is busy, compute directly instead
        return compute_expensive_value()
    },
    else cache_guard => {
        when cache_guard.get(key) {
            is None => {
                let value = compute_expensive_value()
                cache_guard.insert(key, value)
                return value
            },
            else cached => return cached
        }
    }
}
```

**Pattern 3: Poison recovery with logging**

```razorforge
when shared.check_seize(timeout: 1000ms) {
    is TimeoutError => {
        log_error("Lock timeout on critical section")
        return ServiceUnavailableError
    },
    is Error Poisoned poison => {
        log_critical("Lock poisoned, attempting recovery")
        let seized = poison.into_inner()

        # Reset to safe state
        seized.reset_to_defaults()

        log_info("Lock recovered successfully")
        absent
    },
    else seized => {
        seized.process()
        absent
    }
}
```

**Pattern 4: Try-lock for optional optimization**

```razorforge
# Try to use cache, but don't wait for it
when cache.try_seize() {
    is None => {
        # Cache locked, skip optimization
        return slow_path()
    },
    else cache_guard => {
        # Got cache, use fast path
        return fast_path_with_cache(cache_guard)
    }
}
```

### Performance Considerations

| Operation                 | Cost                      | Notes                                     |
|---------------------------|---------------------------|-------------------------------------------|
| `try_seize()` (immediate) | ~15-30ns                  | Same as regular lock attempt              |
| `try_seize(timeout)`      | ~15-30ns to timeout       | Blocks up to timeout                      |
| `check_seize()`           | ~15-30ns + error creation | Slightly more overhead for error handling |
| Lock contention           | Can be high               | Use timeout to avoid indefinite blocking  |

**Optimization tips:**

1. **Use immediate try for hot paths** - `try_seize()` without timeout
2. **Set reasonable timeouts** - Balance responsiveness vs throughput
3. **Prefer `try_` over `check_` for simple cases** - Less error handling overhead
4. **Batch operations** - Once you have the lock, do all work in one go
5. **Avoid retry storms** - Use exponential backoff, not tight loops

---

## Thread Safety Primitives

### `Shared<T, Policy>`

**Shared** provides thread-safe shared state using atomic reference counting (Arc) and a configurable locking
strategy.

```razorforge
entity Counter {
    value: s32

    routine increment() {
        me.value += 1
    }
}

let counter = Counter(value: 0)

# Choose policy at creation
let ts_mutex = counter.share(policy: Mutex)      # Arc<Mutex<T>>
let ts_rwlock = counter.share(policy: MultiReadLock)  # Arc<RwLock<T>>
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
let shared = counter.share(policy: Mutex)

seizing shared as c {
    c.increment()
}  # Lock released

seizing shared as c {
    c.increment()
}  # Lock acquired again
```

Each `seizing` block acquires and releases the lock independently.

### Policy in Action

```razorforge
# Mutex - write-heavy workload
let cache = Cache().share(policy: Mutex)
seizing cache as c {
    c.update("key", "value")
    c.update("key2", "value2")
}

# MultiReadLock - read-heavy workload
let config = Config().share(policy: MultiReadLock)

# Many concurrent readers
inspecting config as r {
    show(r.setting)
}

# Occasional exclusive writer
seizing config as w {
    w.setting = new_value
}
```

### Batching Operations

For better performance, batch multiple operations in a single lock:

```razorforge
# Bad: Multiple lock acquisitions
seizing shared as c {
    c.increment()
}
seizing shared as c {
    c.increment()
}
seizing shared as c {
    c.increment()
}

# Good: Single lock acquisition
seizing shared as c {
    c.increment()
    c.increment()
    c.increment()
}
```

**Performance impact:** Lock acquisition has overhead (~15-30ns uncontended). Batching reduces this overhead.

---

## Weak References: `Tracked<T>`

**Tracked** is a unified weak reference type that wraps strong references - either `Retained<T>` (single-threaded)
or `Shared<T, Policy>` (multi-threaded).

**Unified across threading models with explicit wrapping:**

- Single-threaded: `Retained<T>` (Rc) → `Tracked<Retained<T>>` (Weak)
- Multi-threaded: `Shared<T, Policy>` (Arc+Lock) → `Tracked<Shared<T, Policy>>` (Weak)

```razorforge
# Single-threaded
let retained = node.retain()              # Retained<Node>
let weak1 = retained.track()              # Tracked<Retained<Node>>

when weak1.try_recover() {
    is None => show("Node deallocated"),
    else strong => {
        # strong is Retained<Node>
        strong.value = 42
    }
}

# Multi-threaded
let shared = Counter(value: 0).share(policy: Mutex)  # Shared<Counter, Mutex>
let weak2 = shared.track()                           # Tracked<Shared<Counter, Mutex>>

# Try to recover weak reference
when weak2.try_recover() {
    is None => {
        show("Data was deallocated")
    },
    else strong => {
        # strong is Shared<Counter, Mutex>
        seizing strong as s {
            s.increment()
        }
    }
}
```

**Use cases**:

- Breaking reference cycles
- Caches that don't prevent cleanup
- Observer patterns without memory leaks
- Works seamlessly across single and multi-threaded code

**Key insight**: `Tracked` wraps the strong reference type (`Retained` or `Shared`), not the inner data.
This makes recovery semantics crystal clear - you get back the exact strong reference type you tracked.

## Downgrading Seized to Inspected

You can create a read-only view from a unique seized reference (same as single-threaded `Hijacked` → `Viewed`):

```razorforge
seizing shared as s {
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

- Convert unique mutable access (`Seized`) to copyable read-only access (`Inspected`)
- Pass read-only views to functions that shouldn't mutate
- Maintain type safety—the type system prevents mutation through `v`
- Mirrors single-threaded `Hijacked<T>` → `Viewed<T>` downgrading

---

## Iteration and Iterator Permissions (Multi-threaded)

### Multi-threaded Token → Permission Mapping

Multi-threaded iteration uses the same R/RW/RWS permission model as single-threaded. For details on permission levels,
see [RazorForge Memory Model - Iteration](RazorForge-Memory-Model.md#iteration-and-iterator-permissions-single-threaded).

```razorforge
let shared_list = list.share(policy: MultiReadLock)

# R - Read-only iteration (yields Inspected<T>)
inspecting shared_list as i {
    for item in i {
        show(item.value)  # ✅ Read-only access
    }
    # item.increment()  # ❌ Compile error - R permission only
}

# RW - Read-write iteration (yields Seized<T>)
seizing shared_list as s {
    for item in s {
        item.increment()  # ✅ Can mutate element fields
    }
    # s.push(x)     # ❌ BANNED - Seized<T> never allows structural modification
    # s.pop()       # ❌ BANNED - Seized<T> never allows structural modification
    s[0] = new_val  # ✅ OK - can mutate elements
}
```

### Multi-threaded Permission Table

| Token Type           | Permission | Yields         | Structure Modification     |
|----------------------|------------|----------------|----------------------------|
| `Inspected<List<T>>` | R          | `Inspected<T>` | ❌ Never                    |
| `Seized<List<T>>`    | RW         | `Seized<T>`    | ❌ Never (thread-safe)      |
| `List<T>` (.consume) | RWS        | `T` (owned)    | ✅ Consuming - empties list |

**Important:** All tokens (`Inspected<T>`, `Seized<T>`) **never** allow structural modification (push, pop, remove,
etc.). Tokens are temporary borrows for accessing elements, not for transferring ownership. To modify structure of a
shared container, you must extract it from the `Shared` wrapper first to gain exclusive ownership.

**Note:** `Shared<List<T>, Policy>` does not directly support iteration. You must use scoped locking first:

```razorforge
let shared = list.share(policy: Mutex)
# for item in shared { ... }  # ❌ ERROR - would hide lock acquisition!

seizing shared as s {
    for item in s { ... }  # ✅ OK - s is Seized<List<T>>
}

inspecting shared as i {
    for item in i { ... }  # ✅ OK - i is Inspected<List<T>>
}
```

**Why this is better:**

- **Explicit lock acquisition** - you see when locks are held
- **No hidden costs** - prevents implicit lock churn
- **Clear lock scope** - know exactly when structure is locked

### The `@structural` Attribute (Reference)

For details on the `@structural` attribute used to mark structure-modifying methods,
see [RazorForge Memory Model - Structure Modification](RazorForge-Memory-Model.md#structure-modification-and-the-structural-attribute).

**Key point:** All tokens (`Inspected<T>`, `Seized<T>`) **never** allow calling `@structural` methods. Only owned
containers support structural modification. This is consistent with single-threaded tokens (Viewed/Hijacked).

### Why Multi-threaded Is Scoped-Only

Unlike single-threaded tokens, multi-threaded tokens (`Inspected<T>`, `Seized<T>`) require **scoped syntax only**. There
are no `.inspect()` or `.seize()` inline methods.

**Reason 1: Lock operations are fallible**

Single-threaded operations are compile-time checks that always succeed. Multi-threaded lock acquisition is a runtime
operation that can fail (poisoned lock, timeout, etc.) and requires explicit error handling.

**Reason 2: Lock churn destroys performance**

```razorforge
# Hypothetical inline (if it existed) - terrible performance
# shared.seize().method1()  # Acquire + release
# shared.seize().method2()  # Acquire + release (again!)
# shared.seize().method3()  # Acquire + release (again!)

# Scoped syntax - one lock acquisition
seizing shared as s {
    s.method1()  # Lock held
    s.method2()  # Still holding
    s.method3()  # Still holding
}  # Release once
```

**Reason 3: Lock scope clarity**

Scoped syntax makes lock lifetime crystal clear—you know exactly when the lock is acquired (opening brace) and
released (closing brace). This is critical for understanding performance and preventing deadlocks.

```razorforge
# Hypothetical inline - unclear lock lifetime
# for item in shared.seize() {  # When is lock held?
#     process(item)              # Is lock still held?
#     slow_operation()           # Are we blocking other threads?!
# }

# Scoped - crystal clear
seizing shared as s {  # Lock acquired HERE
    for item in s {
        process(item)      # Lock definitely held
        slow_operation()   # We know we're blocking other threads
    }
}  # Lock released HERE
```

### Multi-threaded Iterator Summary

Multi-threaded iterator system:

- ✅ **R/RW/RWS permissions** - same as single-threaded
- ✅ **Automatic token propagation** - iterator yields match lock type
- ✅ **Structure lock during iteration** - prevents iterator invalidation
- ✅ **Scoped-only** - prevents lock churn, makes lock scope explicit
- ✅ **Compile-time safe** - violations caught at compile time

---

## Atomic Operations

For simple counters and flags, use lock-free atomics:

```razorforge
entity AtomicCounter {
    count: Atomic<s32>

    routine increment() {
        me.count.fetch_add(1)  # Lock-free!
    }

    routine get() -> s32 {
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
        when rx.try_receive() {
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
let counter = Counter(value: 0).share()  # Uses default Mutex policy

let handles = List<JoinHandle>()

for i in 0 to 10 {
    let shared = counter  # Shared can be copied (clones Arc)
    let handle = spawn({
        seizing shared as c {
            c.increment()
        }
    })
    handles.push(handle)
}

# Wait for all threads
for handle in handles {
    handle.join()
}

seizing counter as c {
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
    data: Dict<FixedText<letter32, 32>, Text<letter32>>
}

let cache = Cache(data: Dict()).share()  # Default Mutex policy

# Multiple threads can access
seizing cache as c {
    c.data.insert("key", "value")
}

seizing cache as c {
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

    routine log(message: Text<letter32>) {
        me.file.write(message)
    }
}

let logger = Logger(file: File.open("log.txt")).share()  # Default Mutex

# Clone the Arc for each thread
let logger1 = logger
let logger2 = logger

spawn({
    seizing logger1 as l {
        l.log("Thread 1")
    }
})

spawn({
    seizing logger2 as l {
        l.log("Thread 2")
    }
})

# Logger is dropped when last reference is dropped
```

---

## Additional Standard Library Primitives

Beyond the core primitives, the standard library also includes:

### SignalCaster (Condition Variables)

For producer-consumer patterns with efficient waiting:

```razorforge
# Stdlib usage
import concurrency/thread_signal_caster

let caster = SignalCaster()
let queue = Queue().share()  # Default Mutex policy

# Consumer waits efficiently for signal
seizing queue as q {
    while q.is_empty() {
        caster.wait(q)  # Release lock, sleep, re-acquire when signaled
    }
    let item = q.pop()
}

# Producer casts signal to waiting threads
seizing queue as q {
    q.push(item)
    caster.notify_one()  # Wake one waiting thread
}
```

**Implementation:** CondVar (condition variable primitive)

**When to use:**

- Producer-consumer patterns with blocking
- Waiting for state changes (e.g., "wait until count >= 10")
- Event notification between threads

**Why in stdlib:** Channel solves most message-passing needs more safely. SignalCaster is for performance-critical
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
    - Hide `Shared` inside entity methods
    - Provide clean API without exposing locks
    - Example:
   ```razorforge
   entity ThreadSafeCounter {
       inner: Shared<Counter, Mutex>

       routine increment() {
           seizing me.inner as c {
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
    crash!("Something went wrong!")
}  # Lock is poisoned

# Other threads detect poisoning
when shared.check_seize() {
    is Error err => {
        # Lock was poisoned, but can still access data
        let guard = err.into_inner()
        # Recover or propagate error
    },
    else seized => { /* Normal access */ }
}
```

---

## Comparison with Suflae

### Suflae: Automatic Actor Model

```suflae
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
let counter = Counter(value: 0).share()

seizing counter as c {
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

**Core language (3 types + syntax + 1 lock-free):**

- **Shared<T, Policy>** - Multi-threaded reference counting with configurable locking
    - `Mutex` policy → `Arc<Mutex<T>>`
    - `MultiReadLock` policy → `Arc<RwLock<T>>`
    - `RejectEdit` policy → `Arc<T>` (no locks, immutable)
- **Tracked<Shared<T, Policy>>** - Weak references to Shared (explicit wrapping)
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
✅ **Unified weak refs**—`Tracked` wraps both `Retained` and `Shared` with explicit types
✅ **Predictable**—No hidden overhead or surprises
✅ **Thread-safety explicit**—Syntax distinguishes single vs multi-threaded (`viewing`/`hijacking` vs `inspecting`/
`seizing`)
✅ **Data race prevention**—Four complementary strategies ensure thread safety
✅ **Heist-themed consistency**—Naming parallels single-threaded memory model

**Core pattern:**

```razorforge
# 1. Create thread-safe reference with policy
let shared = data.share(policy: Mutex)              # Mutex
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
    - Single-threaded: `Viewed<T>`, `Hijacked<T>`, `Retained<T>`, `Tracked<Retained<T>>`
    - Multi-threaded: `Shared<T, Policy>`, `Inspected<T>`, `Seized<T>`, `Tracked<Shared<T, Policy>>`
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
