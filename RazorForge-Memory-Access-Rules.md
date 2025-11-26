# RazorForge Memory Access Rules: `viewing` and `hijacking`

## Overview

RazorForge provides scoped memory access patterns for safe interaction with **both `resident` and `entity` types**:
**`viewing`** (read-only) and **`hijacking`** (exclusive write access).

These scoped statements produce different token types depending on the source:

**Compile-time scoped access (on direct entity/resident):**

- `viewing entity/resident as v { ... }` → `Viewed<T>` (compile-time checked, zero overhead)
- `hijacking entity/resident as h { ... }` → `Hijacked<T>` (compile-time checked, zero overhead)

**Runtime-checked scoped access (on `Retained<T>`):**

- `viewing shared as w { ... }` → `Witnessed<T>` (RefCell::borrow, can panic)
- `hijacking shared as s { ... }` → `Seized<T>` (RefCell::borrow_mut, can panic)

**Thread-safe scoped access (on `Shared<T, Policy>`):**

- `observing ts as w { ... }` → `Observed<T>` (RwLock::read, MultiReadLock only)
- `seizing ts as s { ... }` → `Seized<T>` (Mutex/RwLock::write)

These access controls prevent data races and ensure memory safety for:

- **`resident`** - Permanent global objects
- **`entity`** - Dynamic runtime objects
- **`Retained<T>`** - Single-threaded shared ownership
- **`Shared<T, Policy>`** - Multi-threaded shared ownership

---

## The Two Access Patterns

| Keyword         | Purpose          | Exclusivity | Can Copy | Token Produced |
|:----------------|:-----------------|:------------|:---------|:---------------|
| **`viewing`**   | Read-only access | Unique      | Yes      | `Viewed<T>`    |
| **`hijacking`** | Exclusive access | Unique      | No       | `Hijacked<T>`  |
| **`observing`** | Read-only lock   | Unique      | Yes      | `Observed<T>`  |
| **`seizing`**   | Exclusive lock   | Unique      | No       | `Seized<T>`    |

---

## Rule 1: Scoped Statement Syntax

**`viewed` and `hijacked` are scoped statements, NOT method calls.**

### ✅ Correct:

```razorforge
viewing logger as v {
    show(v.to_text())
}

hijacking logger as h {
    h.log("Event")
}
```

### ❌ Incorrect:

```razorforge
let v = logger.view()    # ERROR: Not a statement, use 'viewing' instead
let h = logger.hijack()  # ERROR: Not a statement, use 'hijacking' instead
```

---

## Rule 2: `hijacked` is Uniquely Exclusive

**You cannot pass the same `hijacked` token more than once.**

The `hijacked` handle represents unique, exclusive access. Passing it multiple times would violate exclusivity.

### ✅ Allowed:

```razorforge
hijacking logger as h {
    write_log(h)           # Single use
    process_entry(h)       # Single use (sequential)
}
```

### ❌ Not Allowed:

```razorforge
hijacking logger as h {
    some_routine(h, h)      # ERROR: Cannot use same token twice
    merge_logs(h, h)       # ERROR: Violates uniqueness
}
```

**Why?** Two parameters with the same `hijacked` token would imply two exclusive owners, which is impossible.

---

## Rule 3: `viewed` Can Be Copied

**You CAN pass the same `viewed` token multiple times.**

Since `viewed` is read-only, multiple copies are safe.

### ✅ Allowed:

```razorforge
viewing config as v {
    some_routine(v, v)       # OK: Both are read-only
    compare_settings(v, v)  # OK: Safe concurrent reads
}
```

**Why?** Read-only access can be safely shared.

---

## Rule 4: Access the Entire Object

**`viewed` and `hijacked` apply to the entire object, not individual fields.**

You cannot selectively view or hijack parts of an object.

### ✅ Correct:

```razorforge
resident Config {
    setting1: s32,
    setting2: Text
}

global var config = Config(...)

viewing config as v {
    show(v.setting1)  # Access fields through the handle
    show(v.setting2)
}
```

### ❌ Incorrect:

```razorforge
# Cannot do this:
viewing config.setting1 as v {  # ERROR: Must view entire object
    ...
}
```

---

## Rule 5: Scoped `view` from `hijack` Allowed

**You CAN create a `viewed` scope from within a `hijacked` scope.**

This allows temporarily "downgrading" exclusive access to shared read-only access.

### ✅ Allowed:

```razorforge
hijacking logger as h {
    h.log("Start processing")

    # Downgrade to read-only for inspection
    viewing h as v {
        inspect_log_state(v)
        validate_entries(v)
    }

    # Back to exclusive access
    h.log("End processing")
}
```

### ❌ Not Allowed (Opposite Direction):

```razorforge
viewing logger as v {
    hijacking v as h {  # ERROR: Cannot upgrade read to write
        h.log("Fail")
    }
}
```

**Why?** You can safely "downgrade" from exclusive to shared, but not "upgrade" from shared to exclusive (would violate
other readers).

---

## Rule 6: Cannot Promote to `Retained` or `Shared`

**`viewed` and `hijacked` handles cannot be promoted to long-lived references.**

They are scope-bound and cannot escape their scope.

### ❌ Not Allowed:

```razorforge
global var stored_handle: SomeType = ???

hijacking logger as h {
    stored_handle = h.retain()  # ERROR: Cannot escape scope
    stored_handle = h.share()   # ERROR: Cannot escape scope
}

viewing config as v {
    stored_handle = v.retain()  # ERROR: Cannot escape scope
}
```

**Why?** `viewed` and `hijacked` are compile-time scope-bound. Promoting them would allow them to escape their
guaranteed lifetime.

---

## Rule 7: `hijacked` is Not Hijackable

**You cannot hijack a hijacked handle.**

Once you have exclusive access, you already have maximum control.

### ❌ Not Allowed:

```razorforge
hijacking logger as h1 {
    hijacking h1 as h2 {  # ERROR: Already exclusive
        ...
    }
}
```

**Why?** `hijacked` already provides exclusive access. Re-hijacking is redundant and semantically meaningless.

---

## Rule 8: Cannot Return from Within Scoped Blocks

**You cannot use early `return` statements from within scoped access blocks.**

Scoped handles (`Viewed<T>`, `Hijacked<T>`, `Observed<T>`, `Seized<T>`) are bound to their lexical scope and cannot escape. This means you cannot return from the enclosing routine while inside a scoped block.

### ❌ Not Allowed:

```razorforge
routine get_value(node: Node) -> s32 {
    hijacking node as h {
        return h.value  # ERROR: Cannot return from within scoped block
    }
}

routine find_first(list: List<Node>, target: s32) -> Maybe<s32> {
    for node in list {
        viewing node as v {
            if v.value == target {
                return Some(v.value)  # ERROR: Cannot return from scoped block
            }
        }
    }
    return None
}
```

### ✅ Correct Pattern:

```razorforge
# Store the value, then return after block exits
routine get_value(node: Node) -> s32 {
    var result: s32
    hijacking node as h {
        result = h.value
    }
    return result
}

# Use flags or accumulate results outside the scoped block
routine find_first(list: List<Node>, target: s32) -> Maybe<s32> {
    var found: Maybe<s32> = None
    for node in list {
        viewing node as v {
            if v.value == target {
                found = Some(v.value)
            }
        }
        if found is Some {
            break  # Exit loop, but not from within scoped block
        }
    }
    return found
}
```

**Why?** Scoped handles enforce strict lexical scoping to guarantee memory safety. Allowing early returns would complicate the compiler's ability to prove that resources are properly released at the end of the scope.

---

## Complete Example: Safe Concurrent Access with Residents

```razorforge
resident Database {
    var connection_count: s32,
    var query_cache: List<Text>
}

global var db = Database(connection_count: 0, query_cache: List<Text>())

# Multiple readers (safe)
routine reader_task_1() {
    viewing db as v {
        show(f"Connections: {v.connection_count}")
        show(f"Cache size: {v.query_cache.length()}")
    }
}

routine reader_task_2() {
    viewing db as v {
        show(f"Connections: {v.connection_count}")  # Safe: concurrent read
    }
}

# Single writer (exclusive)
routine writer_task() {
    hijacking db as h {
        h.connection_count += 1
        h.query_cache.append("SELECT * FROM users")

        # Can temporarily view for inspection
        viewing h as v {
            validate_cache_integrity(v)
        }

        # Back to writing
        h.connection_count -= 1
    }
}

# Validation function (read-only)
routine validate_cache_integrity(db: viewed<Database>) {
    # Multiple read access is safe
    show(f"Cache has {db.query_cache.length()} entries")
}
```

---

## Complete Example: Scoped Access with Entities

```razorforge
entity Document {
    title: Text,
    content: Text,
    version: s32
}

routine process_document() {
    let doc = Document(
        title: "Report",
        content: "...",
        version: 1
    )

    # Multiple readers can view simultaneously
    viewing doc as v1 {
        viewing doc as v2 {
            # Both can read - safe concurrent access
            show(v1.title)
            show(v2.version)

            # Can pass same viewed token multiple times
            compare_versions(v1, v2)  # OK: both read-only
        }
    }

    # Exclusive write access
    hijacking doc as h {
        h.title = "Final Report"
        h.version += 1

        # Cannot pass same hijacked token twice
        # merge_docs(h, h)  # ERROR: violates uniqueness

        # But can downgrade to viewing within hijacking
        viewing h as v {
            validate_document(v)  # Read-only validation
        }

        # Back to exclusive writing
        h.content = "Updated content"
    }
}

routine compare_versions(d1: viewed<Document>, d2: viewed<Document>) {
    show(f"Comparing: {d1.version} vs {d2.version}")
}

routine validate_document(d: viewed<Document>) {
    show(f"Validating: {d.title}")
}
```

---

## Summary

1. **Scoped statements** - Use `viewing`/`hijacking` syntax, not methods
2. **Unique exclusive access** - `Hijacked<T>`, `Seized<T>` cannot be passed twice (e.g., `f(h, h)`
   fails)
3. **Copyable read-only access** - `Viewed<T>`, `Observed<T>` CAN be passed multiple times (e.g.,
   `f(v, v)` works)
4. **Whole object access** - Must view/hijack entire object, not fields
5. **Downgrade allowed** - Can `viewing`/`observing` from within `hijacking`/`seizing`, but not reverse
6. **No promotion** - Cannot convert scoped tokens to `Retained`/`Shared`
7. **No double hijack** - Exclusive access handles cannot be re-hijacked

**Token type depends on source:**

- Direct entity/resident → `Viewed<T>` / `Hijacked<T>` (compile-time)
- `Retained<T>`
- `Shared<T, Policy>` → `Observed<T>` / `Seized<T>` (runtime locks)

These rules ensure **memory safety** while providing flexible access patterns for concurrent systems programming.

---

## See Also

- [RazorForge Residents](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Residents) - Resident type
  documentation
- [RazorForge Entities](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Entities) - Dynamic reference
  types
- [RazorForge Data Types](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Data-Types) - Type system
  overview
