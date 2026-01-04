# Handles vs Tokens in RazorForge

## Overview

RazorForge distinguishes between **handles** (owning references) and **tokens** (non-owning temporary access). This
distinction is fundamental to understanding what can be stored, returned, and used as variant payloads.

## Handles (Owning/Storable)

**Handles** represent ownership or long-lived references to memory:

- ✅ Can be stored in fields
- ✅ Can be returned from routines
- ✅ Can be used as variant payloads
- ✅ Represent ownership or long-lived references

**Examples:** Owned entities, `Shared<T>`, `Tracked<T>`, `Shared<T, Policy>`, `Tracked<T, Policy>`, `Snatched<T>`

## Tokens (Non-owning/Temporary)

**Tokens** represent temporary borrowed access:

- ❌ Cannot be stored in fields
- ❌ Cannot be returned from routines
- ❌ Cannot be used as variant payloads
- ✅ Represent temporary borrowed access only

**Examples:** `Hijacked<T>`, `Seized<T>`, `Viewed<T>`, `Inspected<T>`

## Memory Access Type Properties

| Type               | Group  | 1. Storable? (Field/Return) | 2. Variant-able? (Payload) | 3. Migratable? (RWM) |
|--------------------|--------|-----------------------------|----------------------------|----------------------|
| Owned Entity       | Handle | ✅ Yes                       | ✅ Yes                      | ✅ Yes                |
| Shared<T>          | Handle | ✅ Yes                       | ✅ Yes                      | ✅ Yes                |
| Tracked<T>         | Handle | ✅ Yes                       | ✅ Yes                      | ❌ No                 |
| Shared<T, Policy>  | Handle | ✅ Yes                       | ✅ Yes                      | ❌ No                 |
| Tracked<T, Policy> | Handle | ✅ Yes                       | ✅ Yes                      | ❌ No                 |
| Snatched           | Handle | ✅ Yes                       | ✅ Yes                      | ✅ Yes                |
| Hijacked           | Token  | ❌ No                        | ❌ No                       | ✅ Yes* (Contextual)  |
| Seized             | Token  | ❌ No                        | ❌ No                       | ✅ Yes* (Contextual)  |
| Viewed             | Token  | ❌ No                        | ❌ No                       | ❌ No                 |
| Inspected          | Token  | ❌ No                        | ❌ No                       | ❌ No                 |

**Column Definitions:**

- **Storable**: Can be stored as struct fields or returned from routines
- **Variant-able**: Can be used as payload in variant cases
- **Migratable**: Can be passed to `migrating` routines (Read-Write-Move analysis)

**Notes:**

- **No Migration in iteration**: `Hijacked<T>` and `Seized<T>` cannot be migrated when obtained from container
  iteration

## Why This Matters

### For Variants

Variants can only hold **handles**, not **tokens**:

```razorforge
# ✅ Valid - handles can be variant payloads
variant Data {
    OWNED: MyEntity                    # Handle - OK
    SHARED: Shared<Node>               # Handle - OK (single-threaded)
    THREADSAFE: Shared<Buffer, Mutex>  # Handle - OK (multi-threaded)
}

# ❌ Invalid - tokens cannot be variant payloads
variant BadData {
    HIJACKED: Hijacked<Node> # ERROR: Token cannot be stored
    VIEWED: Viewed<Buffer>   # ERROR: Token cannot be stored
}
```

### For Fields

Only **handles** can be stored in struct fields:

```razorforge
# ✅ Valid - handles can be fields
entity Container {
    var data: MyEntity                       # Handle - OK
    var shared: Shared<Node>                 # Handle - OK (single-threaded)
    var threadsafe: Shared<Resource, Mutex>  # Handle - OK (multi-threaded)
}

# ❌ Invalid - tokens cannot be fields
entity BadContainer {
    var hijacked: Hijacked<Node>         # ERROR: Token cannot be stored
    var viewed: Viewed<Buffer>           # ERROR: Token cannot be stored
}
```

### For Return Types

Only **handles** can be returned from routines:

```razorforge
# ✅ Valid - handles can be returned
routine get_entity() -> MyEntity {
    return MyEntity()
}

routine get_shared() -> Shared<Node> {
    let node = Node()
    return node.share()
}

# ❌ Invalid - tokens cannot be returned
routine get_hijacked(node: Node) -> Hijacked<Node> {
    return node.hijack()  # ERROR: Cannot return token
}
```

## API Inheritance

All handle and token types **transparently inherit the API** of the underlying type `T`. You can access fields and call
methods directly on the wrapper without unwrapping:

```razorforge
entity Counter {
    var value: S32

    @readonly
    routine get_value() -> S32 {
        return me.value
    }

    routine increment() {
        me.value += 1
    }
}

let counter = Counter(value: 0)

# Viewed<Counter> - read-only access (only @readonly methods)
show(counter.view().value)           # Read .value through Viewed<T>
show(counter.view().get_value())     # Call @readonly method ✅
# counter.view().increment()         # ❌ ERROR: increment() is not @readonly

# Hijacked<Counter> - full read/write access
counter.hijack().value = 10          # Modify .value through Hijacked<T>
counter.hijack().increment()         # Call mutating method ✅

# Shared<Counter> - direct full access
let shared = counter.share()
shared.value = 20                    # Direct field access on Shared<T>
shared.increment()                   # Direct method call on Shared<T>

# Seized<Counter> - exclusive full access
let ts = counter.share!(policy: Mutex)
seizing ts as s {
    s.value = 30                     # Modify .value through Seized<T>
    s.increment()                    # Call mutating method ✅
}

# Inspected<Counter> - read-only access (only @readonly methods)
inspecting ts as i {
    show(i.value)                    # Read .value through Inspected<T>
    show(i.get_value())              # Call @readonly method ✅
    # i.increment()                  # ❌ ERROR: increment() is not @readonly
}
```

**Key points:**

- Wrapper types act as transparent proxies - no unwrapping or dereferencing needed
- **Read-only tokens** (`Viewed<T>`, `Inspected<T>`) can only access `@readonly` methods
- **Mutable tokens** (`Hijacked<T>`, `Seized<T>`, `Shared<T>`) can access all methods

## The Heist Vocabulary

RazorForge uses a "heist" metaphor for memory operations:

| Operation          | Keyword/Method            | Result         | Description              |
|--------------------|---------------------------|----------------|--------------------------|
| Read-only borrow   | `.view()` / `viewing`     | `Viewed<T>`    | Scout the target         |
| Exclusive borrow   | `.hijack()` / `hijacking` | `Hijacked<T>`  | Take control temporarily |
| Ownership transfer | `steal`                   | (source dies)  | Take it, leave nothing   |
| Shared ownership   | `.share()`                | `Shared<T>`    | Split the loot           |
| Weak reference     | `.track()`                | `Tracked<T>`   | Follow from distance     |
| Raw pointer        | `.snatch()`               | `Snatched<T>`  | Grab without safety      |
| Read lock          | `inspecting`              | `Inspected<T>` | Careful examination      |
| Write lock         | `seizing`                 | `Seized<T>`    | Full control             |

### The `steal` Keyword

The `steal` keyword explicitly transfers ownership. The source becomes a deadref after stealing:

```razorforge
let node = Node(42)
list.add_last(steal node)  # Ownership transferred, node is now deadref

# What CAN be stolen:
# ✅ Raw entities, Shared<T>, Tracked<T>

# What CANNOT be stolen (borrowed, don't own):
# ❌ Viewed<T>, Hijacked<T>, Inspected<T>, Seized<T>, Snatched<T>
```

**Principle:** You can only steal what you own. Tokens represent borrowed access.

## Single-threaded vs Multi-threaded Types

### Single-threaded Handles

- **Owned Entity** - Direct ownership
- **Shared<T>** - Reference counted (Rc)
- **Tracked<T>** - Weak reference to Shared
- **Snatched<T>** - Unsafe raw pointer (danger blocks only)

### Multi-threaded Handles

- **Shared<T, Policy>** - Thread-safe shared ownership (Arc)
- **Tracked<T, Policy>** - Weak reference to Shared

### Single-threaded Tokens

- **Viewed<T>** - Read-only temporary access (from `.view()`)
- **Hijacked<T>** - Exclusive temporary access (from `.hijack()`)

### Multi-threaded Tokens

- **Inspected<T>** - Read-only scoped access (from `inspecting` blocks)
- **Seized<T>** - Exclusive scoped access (from `seizing` blocks)

## See Also

- [RazorForge Memory Model](RazorForge-Memory-Model) - Single-threaded memory management
- [RazorForge Concurrency Model](RazorForge-Concurrency-Model) - Multi-threaded memory management
- [RazorForge Variants](RazorForge-Variants) - Variant types and restrictions
- [RazorForge Compiler Analysis](RazorForge-Compiler-Analysis) - Migratable analysis
