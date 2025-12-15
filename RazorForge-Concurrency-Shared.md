# RazorForge Concurrency Model - Shared Types & Locking

## Navigation

- [Overview](RazorForge-Concurrency-Overview.md)
- **[Shared Types & Locking](RazorForge-Concurrency-Shared.md)** (You are here)
- [Atomic & Channels](RazorForge-Concurrency-Primitives.md)
- [Patterns & Best Practices](RazorForge-Concurrency-Patterns.md)

---

# Shared<T, Policy> - Thread-Safe Reference Counting

This section covers `Shared<T, Policy>`, RazorForge's core multi-threaded primitive for thread-safe reference counting
with configurable locking policies.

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

## Advanced Lock Acquisition

For scenarios where you need more control over lock acquisition (timeouts, non-blocking attempts, poison recovery),
RazorForge provides **fallible lock acquisition methods**.

**Quick overview:**

| Method                              | Return Type         | Behavior                                             |
|-------------------------------------|---------------------|------------------------------------------------------|
| `seizing` / `inspecting`            | Direct scope        | Blocks until acquired, panics on poison              |
| `try_seize()` / `try_inspect()`     | `Maybe<Seized<T>>`  | Non-blocking with timeout, returns `None` on failure |
| `check_seize()` / `check_inspect()` | `Result<Seized<T>>` | Full error control, poison recovery                  |

**Example:**

```razorforge
# Try to acquire with timeout
when shared.try_seize(timeout: 1000ms) {
    is None => {
        show("Lock unavailable")
        return
    },
    else seized => {
        seized.value = 100
    }  # Lock released automatically
}
```

For complete details on fallible lock acquisition, timeouts, poison recovery, and idiomatic patterns,
see [RazorForge Advanced Locking](RazorForge-Advanced-Locking).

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

Multi-threaded iteration uses the same R/RW/RWM permission model as single-threaded. For details on permission levels,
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

# RW - Read-write iteration (yields Seized<T>, buffer locked during iteration)
seizing shared_list as s {
    for item in s {
        item.increment()  # ✅ Can mutate element fields
    }
    # s.push(x)     # ❌ BANNED during iteration - would relocate buffer
    # s.pop()       # ❌ BANNED during iteration - would relocate buffer
    s[0] = new_val  # ✅ OK - write operation

    s.push(x)  # ✅ OK outside iteration - Seized has RWM permission when not iterating
}
```

### Multi-threaded Permission Table

| Token Type           | Permission                           | Yields         | Buffer Relocation                        |
|----------------------|--------------------------------------|----------------|------------------------------------------|
| `Inspected<List<T>>` | R                                    | `Inspected<T>` | ❌ Never                                  |
| `Seized<List<T>>`    | RW (iterating) / RWM (not iterating) | `Seized<T>`    | ❌ During iteration / ✅ Outside iteration |
| `List<T>` (.consume) | RWM                                  | `T` (owned)    | ✅ Consuming - empties list               |

**Important:** Migratable operations (push, pop, remove, etc.) are **banned during iteration** for all tokens (
`Inspected<T>`, `Seized<T>`) to prevent iterator invalidation. Outside iteration, exclusive tokens like `Seized<T>` have
RWM permission and can perform migratable operations.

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

### Migratable Modification Inference (Reference)

The compiler automatically infers which methods can trigger buffer relocation (push, pop, remove, etc.) by analyzing
whether they can modify `DynamicSlice` in ways that cause reallocation. For details on how migratable inference works,
see [RazorForge Compiler Analysis - Migratable Modification Inference](RazorForge-Compiler-Analysis.md#migratable-modification-inference).

**Key point:** Migratable operations are **banned during iteration** for all tokens (`Inspected<T>`, `Seized<T>`) to
prevent iterator invalidation. Outside iteration, exclusive tokens have RWM permission. This is consistent with
single-threaded tokens (Viewed/Hijacked).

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

- ✅ **R/RW/RWM permissions** - same as single-threaded
- ✅ **Automatic token propagation** - iterator yields match lock type
- ✅ **Buffer lock during iteration** - prevents iterator invalidation from relocation
- ✅ **Scoped-only** - prevents lock churn, makes lock scope explicit
- ✅ **Compile-time safe** - violations caught at compile time

---

## See Also

- [Overview](RazorForge-Concurrency-Overview.md) - Core principles and data race prevention
- [Atomic & Channels](RazorForge-Concurrency-Primitives.md) - `Atomic<T>`, `Channel<T>`, `SignalCaster`
- [Patterns & Best Practices](RazorForge-Concurrency-Patterns.md) - Common patterns, performance, error handling
- [RazorForge Advanced Locking](RazorForge-Advanced-Locking) - Fallible lock acquisition and timeouts
- [RazorForge Memory Model](RazorForge-Memory-Model) - Single-threaded memory management
