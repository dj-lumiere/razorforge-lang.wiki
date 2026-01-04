# RazorForge Memory Access Rules: `.view()` and `.hijack()`

## Overview

RazorForge provides **two access patterns** for safe memory interaction:

**Inline methods (entities only):**

- `entity.view()` → `Viewed<T>` — Read-only, **inline only** (cannot be stored)
- `entity.hijack()` → `Hijacked<T>` — Exclusive, **inline only** (cannot be stored)

**Scoped blocks (entities, for multiple operations):**

- `viewing entity as v { ... }` → `Viewed<T>` — Storable within block
- `hijacking entity as h { ... }` → `Hijacked<T>` — Storable within block

**Global residents:** Direct access — no tokens needed

**Thread-safe (on `Shared<T, Policy>`):**

- `inspecting shared as o { ... }` → `Inspected<T>` (RwLock::read)
- `seizing shared as s { ... }` → `Seized<T>` (Mutex/RwLock::write)

These access controls prevent data races and ensure memory safety for:

- **`entity`** — Dynamic runtime objects (inline or scoped access)
- **`resident`** — Permanent global objects (direct access)
- **`Shared<T>`** — Single-threaded shared ownership (direct access allowed)
- **`Shared<T, Policy>`** — Multi-threaded shared ownership (scoped syntax required)

---

## The Access Patterns

| Method/Syntax    | Purpose          | Storable?            | Token Produced |
|:-----------------|:-----------------|:---------------------|:---------------|
| **`.view()`**    | Read-only access | **No** - inline only | `Viewed<T>`    |
| **`.hijack()`**  | Exclusive access | **No** - inline only | `Hijacked<T>`  |
| **`viewing`**    | Read-only block  | Yes - within block   | `Viewed<T>`    |
| **`hijacking`**  | Exclusive block  | Yes - within block   | `Hijacked<T>`  |
| **`inspecting`** | Read-only lock   | Yes - within block   | `Inspected<T>` |
| **`seizing`**    | Exclusive lock   | Yes - within block   | `Seized<T>`    |

---

## Rule 1: Inline Methods Cannot Be Stored

**`.view()` and `.hijack()` produce inline-only tokens - they cannot be assigned to variables.**

### ✅ Correct — Inline Use:

```razorforge
# Direct field access
show(node.view().value)

# Direct method call
node.hijack().increment()

# Direct function argument
process(node.hijack())

# Chained access
node.hijack().child.hijack().value = 42
```

### ❌ Incorrect — Cannot Store:

```razorforge
# ERROR: Cannot store inline tokens
let v = node.view()    # COMPILER ERROR
let h = node.hijack()  # COMPILER ERROR
var x = node.view()    # COMPILER ERROR
```

### ✅ For Multiple Operations — Use Scoped Syntax:

```razorforge
hijacking node as h {
    h.value = 42
    h.name = "foo"
    process(h)
}

viewing node as v {
    show(v.value)
    show(v.name)
}
```

---

## Rule 2: The No-Return Rule

**`Viewed<T>` and `Hijacked<T>` tokens cannot be returned from routines.**

This rule, combined with inline-only tokens, eliminates the need for lifetime annotations.

### ❌ Not Allowed:

```razorforge
routine get_view(node: Node) -> Viewed<Node> {
    viewing node as v {
        return v  # ERROR: Cannot return Viewed<T>
    }
}

routine get_hijack(node: Node) -> Hijacked<Node> {
    hijacking node as h {
        return h  # ERROR: Cannot return Hijacked<T>
    }
}
```

### ✅ Correct Patterns:

```razorforge
# Return the VALUE, not the token
routine get_value(node: Node) -> S32 {
    return node.view().value
}

# Use callbacks for borrowed access
routine with_node(node: Node, action: Routine<Hijacked<Node>, Blank>) {
    hijacking node as h {
        action(h)
    }
}
```

**Why?** By forbidding token returns and storage, RazorForge achieves memory safety without lifetime annotations.

---

## Rule 3: `Hijacked<T>` is Uniquely Exclusive

**You cannot pass the same `Hijacked<T>` token more than once in a single call.**

The `Hijacked<T>` handle represents unique, exclusive access. Passing it multiple times would violate exclusivity.

### ✅ Allowed — Sequential Use:

```razorforge
hijacking logger as h {
    write_log(h)           # Single use
    process_entry(h)       # Single use (sequential is fine)
}
```

### ❌ Not Allowed — Same Call:

```razorforge
hijacking logger as h {
    some_routine(h, h)      # ERROR: Cannot use same token twice in one call
    merge_logs(h, h)        # ERROR: Violates uniqueness
}
```

**Why?** Two parameters with the same `Hijacked<T>` token would imply two exclusive owners, which is impossible.

---

## Rule 4: `Viewed<T>` Can Be Passed Multiple Times

**You CAN pass the same `Viewed<T>` token multiple times.**

Since `Viewed<T>` is read-only, multiple copies are safe.

### ✅ Allowed:

```razorforge
viewing config as v {
    some_routine(v, v)       # OK: Both are read-only
    compare_settings(v, v)   # OK: Safe concurrent reads
}
```

**Why?** Read-only access can be safely shared.

---

## Rule 5: Access the Entire Object

**`.view()` and `.hijack()` apply to the entire object, not individual fields.**

You cannot selectively view or hijack parts of an object.

### ✅ Correct:

```razorforge
entity Config {
    var setting1: S32,
    var setting2: Text
}

let config = Config(setting1: 42, setting2: "test")

# View whole object, access fields inline
show(config.view().setting1)
show(config.view().setting2)

# Or use scoped for multiple operations
viewing config as v {
    show(v.setting1)
    show(v.setting2)
}
```

### ❌ Incorrect:

```razorforge
# Cannot do this:
config.setting1.view()  # ERROR: Must view entire object
```

---

## Rule 6: Downgrade from `Hijacked<T>` to `Viewed<T>` Allowed

**You CAN call `.view()` on a `Hijacked<T>` token to get read-only access.**

This allows temporarily "downgrading" exclusive access to shared read-only access.

### ✅ Allowed:

```razorforge
hijacking logger as h {
    h.log("Start processing")

    # Downgrade inline for inspection
    inspect_log_state(h.view())
    validate_entries(h.view())

    # Back to exclusive access
    h.log("End processing")
}
```

### ❌ Not Allowed (Opposite Direction):

```razorforge
viewing logger as v {
    v.hijack()  # ERROR: Cannot upgrade read to write
}
```

**Why?** You can safely "downgrade" from exclusive to shared, but not "upgrade" from shared to exclusive (would violate
other readers).

---

## Rule 7: Cannot Promote to `Shared`

**`Viewed<T>` and `Hijacked<T>` handles cannot be promoted to long-lived references.**

They are temporary and cannot escape their scope.

### ❌ Not Allowed:

```razorforge
global var stored_handle: SomeType = ???

hijacking logger as h {
    stored_handle = h.share()  # ERROR: Cannot promote temporary token
}

viewing config as v {
    stored_handle = v.share()  # ERROR: Cannot promote temporary token
}
```

**Why?** `Viewed<T>` and `Hijacked<T>` are temporary tokens. Promoting them would allow them to escape and create
dangling references.

---

## Rule 8: `Hijacked<T>` Cannot Be Re-Hijacked

**You cannot hijack a `Hijacked<T>` handle.**

Once you have exclusive access, you already have maximum control.

### ❌ Not Allowed:

```razorforge
hijacking logger as h1 {
    h1.hijack()  # ERROR: Already exclusive
}
```

**Why?** `Hijacked<T>` already provides exclusive access. Re-hijacking is redundant and semantically meaningless.

---

## Rule 9: Explicit Ownership Transfer with `steal`

**Use `steal` keyword for explicit ownership transfer. No implicit moves.**

### ✅ Correct:

```razorforge
let node = Node(42)
list.add_last(steal node)  # Explicit: node becomes deadref

let a = Node(1)
let b = steal a  # Explicit: a becomes deadref, b owns node
```

### ❌ Incorrect:

```razorforge
let node = Node(42)
list.add_last(node)  # ERROR: Must use steal for ownership transfer
```

**What CAN be stolen:**

| Type           | `steal` Allowed? | Reason                              |
|----------------|------------------|-------------------------------------|
| Raw entity     | ✅ Yes            | Full ownership                      |
| `Shared<T>`    | ✅ Yes            | Transfer the handle                 |
| `Tracked<T>`   | ✅ Yes            | Transfer weak reference             |
| `Viewed<T>`    | ❌ No             | Borrowed, don't own                 |
| `Hijacked<T>`  | ❌ No             | Borrowed, don't own                 |
| `Inspected<T>` | ❌ No             | Lock guard, don't own               |
| `Seized<T>`    | ❌ No             | Lock guard, don't own               |
| `Snatched<T>`  | ❌ No             | Raw pointer, no ownership semantics |

**Why?** RazorForge requires explicit ownership transfers to make every move visible at the call site. You can only steal what you own.

---

## Rule 10: Scoped Tokens Cannot Escape Their Block

**Tokens created with `viewing`/`hijacking` cannot escape their scoped block.**

### ❌ Not Allowed:

```razorforge
var escaped: Viewed<Node>

viewing node as v {
    escaped = v  # ERROR: Token cannot escape scope
}
use(escaped)  # Would be dangling!
```

### ✅ Correct - Extract Values:

```razorforge
var value: S32

viewing node as v {
    value = v.value  # OK: Extract the value, not the token
}
use(value)  # Fine: value is a copy
```

---

## Complete Example: Safe Access with Global Residents

Global residents use **direct access** — no tokens needed:

```razorforge
resident Database {
    var connection_count: S32
    var query_cache: List<Text>
}

global var db = Database(connection_count: 0, query_cache: List())

# Direct access - no tokens needed for global residents
routine reader_task() {
    show(f"Connections: {db.connection_count}")
    show(f"Cache size: {db.query_cache.length()}")
}

routine writer_task() {
    db.connection_count += 1
    db.query_cache.append("SELECT * FROM users")

    # Call validation with current values
    validate_cache_integrity(db.query_cache.length())

    db.connection_count -= 1
}

routine validate_cache_integrity(cache_size: S32) {
    show(f"Cache has {cache_size} entries")
}
```

---

## Complete Example: Access with Entities

```razorforge
entity Document {
    var title: Text
    var content: Text\
    var version: S32
}

routine process_document() {
    let doc = Document(
        title: "Report",
        content: "...",
        version: 1
    )

    # Inline reads
    show(doc.view().title)
    show(doc.view().version)

    # Scoped for multiple reads
    viewing doc as v {
        compare_versions(v, v)  # OK: both read-only, can pass same token
    }

    # Scoped for exclusive write access
    hijacking doc as h {
        h.title = "Final Report"
        h.version += 1

        # Cannot pass same hijacked token twice in one call
        # merge_docs(h, h)  # ERROR: violates uniqueness

        # But can downgrade inline for validation
        validate_document(h.view())

        # Back to exclusive writing
        h.content = "Updated content"
    }

    # Ownership transfer to container
    archive.add_last(steal doc)  # doc becomes deadref
}

routine compare_versions(d1: Viewed<Document>, d2: Viewed<Document>) {
    show(f"Comparing: {d1.version} vs {d2.version}")
}

routine validate_document(d: Viewed<Document>) {
    show(f"Validating: {d.title}")
}
```

---

## Summary

1. **Inline-only tokens** — `.view()`/`.hijack()` cannot be stored in variables
2. **Scoped syntax** — Use `viewing`/`hijacking` blocks for multiple operations
3. **No-return rule** — Tokens cannot be returned from routines (eliminates lifetime annotations)
4. **Unique exclusive access** — `Hijacked<T>` cannot be passed twice in same call
5. **Copyable read-only access** — `Viewed<T>` CAN be passed multiple times
6. **Whole object access** — Must view/hijack an entire object, not fields
7. **Downgrade allowed** — Can `.view()` from `Hijacked<T>`, but cannot upgrade from `Viewed<T>`
8. **No promotion** — Cannot convert temporary tokens to `Shared`
9. **No double hijack** — Exclusive access handles cannot be re-hijacked
10. **Explicit ownership** — Use `steal` keyword for ownership transfer (no implicit moves)
11. **No scope escape** — Scoped tokens cannot escape their block

**Token types:**

- Direct entity → `Viewed<T>` / `Hijacked<T>` (inline or scoped, cannot escape)
- Global resident → Direct access (no tokens needed)
- `Shared<T>` → Direct access allowed (no view/hijack needed)
- `Shared<T, Policy>` → `Inspected<T>` / `Seized<T>` (scoped syntax with `inspecting`/`seizing`)

These rules ensure **memory safety** without lifetime annotations while providing flexible access patterns.

---

## See Also

- [RazorForge Residents](RazorForge-Residents) — Resident type documentation
- [RazorForge Entities](RazorForge-Entities) — Dynamic reference types
- [RazorForge Data Types](RazorForge-Data-Types) — Type system overview
- [RazorForge Concurrency Model](RazorForge-Concurrency-Model) — Thread-safe access with `inspecting`/`seizing`
