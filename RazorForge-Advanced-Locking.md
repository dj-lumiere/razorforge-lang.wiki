# RazorForge Advanced Locking

## Overview

This document covers **advanced lock acquisition** techniques in RazorForge's multi-threaded concurrency model. For
basic concurrency concepts, see [RazorForge Concurrency Model](RazorForge-Concurrency-Model).

While `seizing` and `inspecting` syntax blocks until the lock is acquired (and panics on poison), RazorForge provides *
*fallible lock acquisition methods** for scenarios where you need more control over timeouts, non-blocking attempts, or
explicit poison handling.

**Related documentation:**

- [RazorForge Concurrency Model](RazorForge-Concurrency-Model) - Core concurrency primitives
- [RazorForge Memory Model](RazorForge-Memory-Model) - Single-threaded memory management

---

## Table of Contents

- [Three Ways to Acquire a Lock](#three-ways-to-acquire-a-lock)
- [try_seize() / try_inspect() — Simple Fallible Acquisition](#try_seize--try_inspect--simple-fallible-acquisition)
- [check_seize() / check_inspect() — Full Error Control](#check_seize--check_inspect--full-error-control)
- [Scope-Bound Semantics](#scope-bound-semantics)
- [Comparison: Three Tiers](#comparison-three-tiers)
- [Lock Lifetime Visualization](#lock-lifetime-visualization)
- [Idiomatic Patterns](#idiomatic-patterns)
- [Performance Considerations](#performance-considerations)

---

## Three Ways to Acquire a Lock

RazorForge provides a three-tier API for lock acquisition, offering progressive complexity:

| Method                              | Return Type                                  | Behavior                                                          | Use Case                      |
|-------------------------------------|----------------------------------------------|-------------------------------------------------------------------|-------------------------------|
| `seizing` / `inspecting`            | Direct scope                                 | Blocks until acquired, panics on poison                           | Happy path, expect success    |
| `try_seize()` / `try_inspect()`     | `Maybe<Seized<T>>` / `Maybe<Inspected<T>>`   | Non-blocking with optional timeout, returns `None` on ANY failure | Quick availability check      |
| `check_seize()` / `check_inspect()` | `Result<Seized<T>>` / `Result<Inspected<T>>` | Non-blocking with optional timeout, discriminates error types     | Full control, poison recovery |

All three methods produce **scope-bound tokens** that cannot escape their scope, ensuring locks are released
automatically.

---

## `try_seize()` / `try_inspect()` — Simple Fallible Acquisition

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

---

## `check_seize()` / `check_inspect()` — Full Error Control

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

---

## Scope-Bound Semantics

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

---

## Comparison: Three Tiers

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

---

## Lock Lifetime Visualization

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

---

## Idiomatic Patterns

### Pattern 1: Retry with Exponential Backoff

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

### Pattern 2: Fallback to Alternative Action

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

### Pattern 3: Poison Recovery with Logging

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

### Pattern 4: Try-Lock for Optional Optimization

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

---

## Performance Considerations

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

## Summary

RazorForge provides three tiers of lock acquisition:

✅ **Tier 1: `seizing` / `inspecting`** - Simple blocking syntax for happy path
✅ **Tier 2: `try_seize()` / `try_inspect()`** - Binary success/failure with optional timeout
✅ **Tier 3: `check_seize()` / `check_inspect()`** - Full error control with poison recovery

**All tokens are scope-bound** - Cannot escape their scope, ensuring automatic lock release.

**Choose based on your needs:**

- Use **Tier 1** for most code (expect success)
- Use **Tier 2** for quick availability checks and retry logic
- Use **Tier 3** when you need poison recovery or detailed error handling

The three-tier design provides flexibility while maintaining safety and clarity.
