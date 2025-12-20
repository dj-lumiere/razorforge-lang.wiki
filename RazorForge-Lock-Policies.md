# RazorForge Lock Policies

## Overview

Lock policies in RazorForge control the synchronization behavior of `Shared<T, P>` types. The policy type parameter `P`
determines how concurrent access to shared data is managed.

All lock policies implement the marker `protocol LockPolicy`, which is a compile-time constraint with zero runtime
overhead.

## The Three Lock Policies

### 1. Mutex - Exclusive Locking

**File:** `stdlib/memory/controller/Mutex.rf`

**Purpose:** Provides mutual exclusion - only one thread can access the data at a time.

**Equivalent to:**

- Rust: `Mutex<T>`
- C++: `std::mutex`
- POSIX: `pthread_mutex`

**Data Layout:**

```razorforge
record Mutex follows LockPolicy {
    private locked: Atomic<bool>
}
```

**Methods:**

- `acquire()` - Block until lock is acquired
- `try_acquire() -> bool` - Try to acquire without blocking
- `release()` - Release the lock
- `is_locked() -> bool` - Check if locked (debugging)

**Performance:**

- Lock acquisition: ~15-30ns (uncontended)
- Simple spinlock implementation
- Best for: Short critical sections, write-heavy workloads

**Usage:**

```razorforge
let shared = counter.share<Mutex>()  # Shared<Counter, Mutex>

seizing shared as s {
    s.increment()  # Only one thread at a time
}
```

---

### 2. MultiReadLock - Read-Write Lock

**File:** `stdlib/memory/controller/MultiReadLock.rf`

**Purpose:** Allows multiple concurrent readers OR one exclusive writer. Optimized for read-heavy workloads.

**Equivalent to:**

- Rust: `RwLock<T>`
- C++: `std::shared_mutex`
- POSIX: `pthread_rwlock`

**Data Layout:**

```razorforge
record MultiReadLock follows LockPolicy {
    private readers: Atomic<s32>  # Number of active readers
    private writer: Atomic<bool>  # Is a writer active?
}
```

**Methods:**

- `acquire_read()` - Block until read lock acquired (shared)
- `try_acquire_read() -> bool` - Try to acquire read lock
- `release_read()` - Release read lock
- `acquire_write()` - Block until write lock acquired (exclusive)
- `try_acquire_write() -> bool` - Try to acquire write lock
- `release_write()` - Release write lock
- `reader_count() -> s32` - Get active reader count (debugging)
- `is_write_locked() -> bool` - Check if write-locked (debugging)

**Performance:**

- Read lock: ~10-20ns (uncontended)
- Write lock: ~20-35ns (uncontended)
- Scales well with many concurrent readers
- Best for: Read-heavy workloads (>80% reads)

**Usage:**

```razorforge
let shared = config.share<MultiReadLock>()  # Shared<Config, MultiReadLock>

# Multiple threads can read concurrently
inspecting shared as r {
    show(r.setting)  # Shared read access
}

# Exclusive write access
seizing shared as w {
    w.setting = new_value  # Exclusive write access
}
```

---

### 3. RejectEdit - Immutable (No Locking)

**File:** `stdlib/memory/controller/RejectEdit.rf`

**Purpose:** Immutable shared data. No synchronization needed since data cannot be modified.

**Equivalent to:**

- Rust: `Arc<T>` (without `Mutex` or `RwLock`)
- C++: `shared_ptr<const T>`

**Data Layout:**

```razorforge
record RejectEdit follows LockPolicy {
    # Empty - no lock state needed
}
```

**Methods:**

- None - data is immutable, no locking required

**Performance:**

- Zero overhead - no locks
- Direct field access allowed
- Best for: Configuration, constants, read-only data

**Usage:**

```razorforge
let shared = config.share<RejectEdit>()  # Shared<Config, RejectEdit>

# Direct access - no locking!
show(shared.setting)  # Zero overhead

# Can also use viewing for consistency
viewing shared as v {
    show(v.setting)
}
```

**Note:** Cannot use `seizing` or `inspecting` with `RejectEdit` - data is immutable by design.

---

## Policy Selection Guide

### Decision Tree

```
Is your data modified after creation?
  NO  → Use RejectEdit (zero overhead)
  YES → Continue...

Is your workload read-heavy (>80% reads)?
  YES → Use MultiReadLock (concurrent reads)
  NO  → Continue...

Use Mutex (simplest, good default)
```

### Performance Comparison

| Policy          | Read Cost | Write Cost | Concurrent Reads | Use Case            |
|-----------------|-----------|------------|------------------|---------------------|
| `Mutex`         | ~15-30ns  | ~15-30ns   | ❌ No             | Write-heavy, simple |
| `MultiReadLock` | ~10-20ns  | ~20-35ns   | ✅ Yes            | Read-heavy (>80%)   |
| `RejectEdit`    | 0ns       | N/A        | ✅ Yes            | Immutable data      |

### Examples by Use Case

**Configuration (immutable):**

```razorforge
let config = Config(setting: "value").share<RejectEdit>()
show(config.setting)  # Direct access, zero overhead
```

**Cache (read-heavy):**

```razorforge
let cache = Cache().share<MultiReadLock>()

# Many concurrent readers
inspecting cache as c {
    let value = c.lookup(key)
}

# Occasional writer
seizing cache as c {
    c.insert(key, value)
}
```

**Counter (write-heavy):**

```razorforge
let counter = Counter(value: 0).share<Mutex>()

seizing counter as c {
    c.increment()
}
```

---

## Type Safety and Compile-Time Specialization

### Marker Protocol

`LockPolicy` is a **marker protocol** - it has no methods, only serves as a compile-time type constraint:

```razorforge
protocol LockPolicy {
    pass  # Marker - no methods
}
```

This ensures:

- ✅ Only valid lock types can be used as `P`
- ✅ Zero runtime overhead (no vtable)
- ✅ Compiler specializes code for each policy
- ✅ Type errors caught at compile time

### Memory Layout

All `Shared<T, P>` have the same size regardless of policy:

```razorforge
record Shared<T, P>
requires P follows LockPolicy {
    private controller: Snatched<MultiShareController>  # uaddr
    private data_ptr: Snatched<T>                        # uaddr
    private lock: Snatched<P>                            # uaddr
}
# Size: 3 × uaddr (always)
```

Even though `RejectEdit` is empty and `MultiReadLock` has two fields, all `Shared<T, *>` are the same size because
`Snatched<P>` is pointer-sized.

---

## Implementation Details

### Lock Acquisition Flow

**Mutex (spinlock):**

```razorforge
loop {
    when locked.compare_exchange(false, true) {
        is true => break,  # Got it!
        is false => pass   # Retry
    }
}
```

**MultiReadLock (read):**

```razorforge
loop {
    when writer.load() is false {
        readers.fetch_add(1)
        when writer.load() is false => break  # Success
        # Writer appeared, back out
        readers.fetch_sub(1)
    }
}
```

**MultiReadLock (write):**

```razorforge
# Acquire writer flag
loop {
    when writer.compare_exchange(false, true) {
        is true => break
        is false => pass
    }
}
# Wait for readers to finish
loop {
    when readers.load() is 0 => break
}
```

### Integration with Shared<T, P>

The `seizing` and `inspecting` keywords automatically handle lock acquisition:

```razorforge
# For Shared<T, Mutex>
seizing shared as s {
    # Internally: shared.lock.acquire()
    s.do_work()
}  # Internally: shared.lock.release()

# For Shared<T, MultiReadLock>
inspecting shared as r {
    # Internally: shared.lock.acquire_read()
    show(r.value)
}  # Internally: shared.lock.release_read()

seizing shared as w {
    # Internally: shared.lock.acquire_write()
    w.value = 42
}  # Internally: shared.lock.release_write()
```

---

## See Also

- [RazorForge Memory Model](RazorForge-Memory-Model.md) - Single-threaded memory management
- [RazorForge Concurrency Model](RazorForge-Concurrency-Model.md) - Multi-threaded concurrency
- [RazorForge Handles vs Tokens](RazorForge-Handles-vs-Tokens.md) - Handle and token distinctions
