# RazorForge Memory Model (Single-threaded)

## Overview

This document covers **single-threaded memory management** in RazorForge. For multi-threaded concurrency,
see [RazorForge Concurrency Model](RazorForge-Concurrency-Model).

**Two access models:**

**Entities (local/heap):**

- **`.view()`** → `Viewed<T>` – Read-only temporary access (source preserved)
- **`.hijack()`** → `Hijacked<T>` – Exclusive temporary access (source preserved)
- **`steal`** – Ownership transfer keyword (source becomes deadref)

**Residents (global only):**

- **Direct access** – No tokens needed for single-threaded access
- For multi-threaded: wrap in `Shared<T, Policy>` and use `inspecting`/`seizing`

**Long-lived references (entities only):**

- **`Shared<T>`** – Reference counted ownership (Rc, from `.share()`) - direct access allowed
- **`Tracked<T>`** – Weak references to Shared (from `.track()` on Shared)

**Unsafe raw access:**

- **`Snatched<T>`** – Raw memory access (from `.snatch()` in `danger!` blocks)

**Key rules:**

- `Viewed<T>` and `Hijacked<T>` tokens **cannot be returned** from routines (no lifetime annotations needed)
- `.view()`/`.hijack()` **preserve the source** – entity is usable again when token dies
- `steal` **kills the source** – entity becomes deadref permanently

For multi-threaded concurrency (`Shared<T, Policy>`, `Tracked<T, Policy>`, `Inspected<T>`, `Seized<T>` via
`inspecting`/`seizing` scoped syntax),
see [RazorForge Concurrency Model](RazorForge-Concurrency-Model).

---

## Table of Contents

- [The Story of Memory](#the-story-of-memory)
- [Core Concept: Links, Not Ownership](#core-concept-links-not-ownership)
- [The Floating Entity Rule](#the-floating-entity-rule)
- [The Invalidation Principle](#the-invalidation-principle)
- [Temporary Access Tokens](#temporary-access-view-and-hijack-entities-only)
- [The No-Return Rule](#the-no-return-rule)
- [No Partial Access](#no-partial-access)
- [Inline Equivalency](#inline-equivalency)
- [Core Operations](#core-operations)
- [Shared/Tracked Handles](#sharedtracked-handles)
- [Memory Operation Matrix](#memory-operation-matrix)
- [Common Patterns](#common-patterns)
- [Design Philosophy and Comparisons](#design-philosophy-and-comparisons)
- [Summary](#summary)

**Related Documentation:**

- [RazorForge Compiler Analysis](RazorForge-Compiler-Analysis) - Method mutation and migratable inference
- [RazorForge Containers And Iterators](RazorForge-Containers-And-Iterators) - Container semantics and iterator
  permissions
- [RazorForge Design Philosophy](RazorForge-Design-Philosophy) - Language comparisons and philosophy
- [RazorForge Concurrency Model](RazorForge-Concurrency-Model) - Multi-threaded programming
- [RazorForge Handles vs Tokens](RazorForge-Handles-vs-Tokens) - Handle vs Token distinction and property table

---

## The Story of Memory

RazorForge single-threaded memory management follows a simple narrative:

1. **routines create floating entities** – exist in memory but no one has a link to them
2. **First person establishes a link** – "catching" creates a symbolic link (pointer) to the entity
3. **Creating tokens invalidates source** – each token transformation breaks the previous link
4. **Out of scope = everything dies** – links severed, entities destroyed, no questions asked

The `!` suffix marks operations that can crash/panic on invalid use – these are the "dangerous" actions in our story.

## Core Concept: Links, Not Ownership

When you "catch" a floating entity, you're not taking possession – you're establishing a symbolic link to it:

```razorforge
public routine __create__() -> Node {
    return Node(42)  # entity exists in memory, floating (no links yet)
}

let mine = Node()  # 'mine' establishes first link to the floating entity
                   # NOT moving/copying, just creating a pointer
```

## Temporary Access: `.view()` and `.hijack()` (Entities Only)

RazorForge provides **inline method syntax** for safe, temporary access to entities.

**Note:** Global residents use **direct access** instead - no tokens needed.

### `.view()` — Inline Read-Only Access

**Syntax:** `entity.view().field` or `f(entity.view())`

```razorforge
let node = Node(42)
show(node.view().value)     # ✅ Inline use
process(node.view())        # ✅ Direct function argument
```

**Properties:**

- ✅ Read-only access
- ✅ **Inline only** – cannot be stored in a variable
- ✅ Can be used multiple times (e.g., `f(v.view(), v.view())` is allowed)
- ✅ Multiple viewers can coexist

**Returns:** `Viewed<T>` token (inline only)

### `.hijack()` — Inline Exclusive Access

**Syntax:** `entity.hijack().field` or `f(entity.hijack())`

```razorforge
let node = Node(42)
node.hijack().value += 1    # ✅ Inline use
process(node.hijack())      # ✅ Direct function argument
```

**Properties:**

- ✅ Exclusive write access (single-threaded only)
- ✅ **Inline only** – cannot be stored in a variable
- ❌ Cannot be used twice in same expression (e.g., `f(h.hijack(), h.hijack())` is error)

**Returns:** `Hijacked<T>` token (inline only)

### Scoped Access — For Multiple Operations

When you need to perform **multiple operations** on the same entity, use scoped syntax:

```razorforge
let node = Node(42)

# Multiple operations - use scoped syntax
hijacking node as h {
    h.value = 42
    h.name = "foo"
    process(h)
}  # h dies here, node usable again

viewing node as v {
    show(v.value)
    show(v.name)
}
```

### Multiple Scoped Access — Comma Syntax

When you need to access **multiple entities** simultaneously, use comma-separated syntax:

```razorforge
let a = Node(1)
let b = Node(2)
let c = Node(3)

# Access multiple entities with comma syntax
viewing a as av, b as bv, c as cv {
    process(av, bv, cv)
    show(f"Values: {av.value}, {bv.value}, {cv.value}")
}  # All tokens die here, originals usable again

# Mix viewing and hijacking
viewing a as av, hijacking b as bh {
    bh.value = av.value * 2
    show(f"Doubled: {bh.value}")
}

# All hijacking for multiple writes
hijacking a as ah, b as bh, c as ch {
    ah.value = 10
    bh.value = 20
    ch.value = 30
}
```

### `steal` — Ownership Transfer Keyword

**Syntax:** `steal entity`

```razorforge
let node = Node(42)
list.add_last(steal node)  # Explicit ownership transfer
# node is now deadref
```

**Properties:**

- ✅ Transfers full ownership to receiver
- ✅ Source becomes deadref (invalid)
- ✅ Required for passing entities to containers or routines expecting ownership
- ✅ No implicit moves – always explicit
- ✅ Keyword (not method) – visually distinct, emphasizes destructive nature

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

**Principle:** You can only steal what you own. Tokens represent borrowed access – you can't give away what isn't yours.

### Access Rules

1. **Inline tokens** – `.view()`/`.hijack()` must be used inline, cannot be stored
2. **Scoped tokens** – Use `viewing`/`hijacking` blocks for multiple operations
3. **Uniqueness** – `Hijacked<T>` cannot be used twice in same expression
4. **No return** – Tokens cannot be returned from routines
5. **Whole object access** – Must access the entire object, not individual fields
6. **Downgrade allowed** – Can call `.view()` within `hijacking` block
7. **No promotion** – Cannot convert temporary tokens to `Shared`
8. **Explicit ownership** – Use `steal` keyword for ownership transfer (no implicit moves)

### Example: All Access Patterns

```razorforge
entity Counter {
    var value: S32
}

let counter = Counter(value: 0)

# Inline read-only access
show(counter.view().value)

# Inline mutable access
counter.hijack().value += 1

# Multiple operations - use scoped syntax
hijacking counter as h {
    h.value += 10
    h.value *= 2

    # Downgrade to read-only within hijack
    viewing h as v {
        show(v.value)
    }
}

# ❌ NOT ALLOWED - cannot store inline tokens
# let v = counter.view()   # ERROR
# let h = counter.hijack() # ERROR

# Ownership transfer
list.add_last(steal counter)  # counter is now deadref
```

### Access Token Categories

RazorForge provides **three categories** of single-threaded access tokens:

#### Temporary Tokens (Cannot Be Returned) – Entities Only

These are created by `.view()`/`.hijack()` methods on entities and cannot be stored or returned:

- 👁️ **`Viewed<T>`** – Read-only access (from `.view()` on entity)
- ✋ **`Hijacked<T>`** – Exclusive access (from `.hijack()` on entity)

**Properties:**

- ✅ **Source preserved** – entity usable again when token goes out of scope
- ✅ Cannot be returned from routines
- ✅ Cannot be stored in fields
- ✅ Compile-time enforced
- ✅ Zero runtime overhead

**Note:** Global residents use **direct access** instead – no `.view()`/`.hijack()` needed.

#### Long-Lived Tokens (Can Be Stored/Returned)

These are created by token methods and invalidate the source:

- 🟢 **`Shared<T>`** (from `share`) – Reference counted ownership with direct access (Rc)
- 🟤 **`Tracked<T>`** (from `track`) – Weak observer to Shared (doesn't prevent destruction)

**Properties:**

- ✅ Can be stored in fields
- ✅ Can be returned from functions
- ✅ Reference counted (for Shared), weak reference (for Tracked)
- ✅ Direct field access (for Shared)
- ⚠️ Invalidates source

**Note:** `Shared<T>` allows direct field mutation – no scoped access needed:

```razorforge
let shared = node.share()
shared.value = 10  # Direct access, no viewing/hijacking required
```

**Tracked usage:**

```razorforge
let shared = node.share()
let weak = shared.track()  # Tracked<Node>

when weak.try_recover() {
    is none => show("Node was deallocated")
    else strong => {
        # strong is Shared<Node>
        strong.value = 42
    }
}
```

#### Unsafe Raw Pointers

These bypass all safety mechanisms:

- ⚠️ **`Snatched<T>`** (from `.snatch()` in `danger!` blocks) – Raw reference with no safety checks, use
  `reveal_as<T>()` to access

**Properties:**

- ⚠️ No lifetime checking
- ⚠️ No borrow checking
- ⚠️ Can only be created in `danger` blocks
- ⚠️ Undefined behavior if used incorrectly

#### Key Differences

| Aspect           | Temporary Tokens                | Long-Lived Tokens                         | Unsafe Raw              |
|------------------|---------------------------------|-------------------------------------------|-------------------------|
| **Creation**     | `.view()`/`.hijack()` on entity | `.share()` → Shared, `.track()` → Tracked | `.snatch()` in `danger` |
| **Lifetime**     | Cannot be returned              | Can be stored/returned                    | Manual                  |
| **Checking**     | Compile-time                    | Reference counted (RC for Shared, Weak)   | none                    |
| **Invalidation** | No (temporary borrow)           | Yes (source becomes deadref)              | N/A                     |
| **Safety**       | ✅ Always safe                   | ✅ Safe (RC/Weak)                          | ⚠️ Unsafe               |
| **Use Case**     | Temporary access to entities    | Persistent references, cycle prevention   | FFI, low-level          |

---

## The No-Return Rule

**Key Design Decision:** `Viewed<T>` and `Hijacked<T>` tokens **cannot be returned** from routines.

This single rule eliminates the need for lifetime annotations:

```razorforge
# ❌ FORBIDDEN - Cannot return temporary tokens
routine get_view(node: Node) -> Viewed<Node> {
    return node.view()  # COMPILER ERROR: Cannot return Viewed<T>
}

# ✅ ALLOWED - Return the data, not the token
routine get_value(node: Node) -> S32 {
    return node.hijack().value  # Return the VALUE, not the token
}

# ✅ ALLOWED - Use callbacks for borrowed access
routine with_node(node: Node, action: Routine<Hijacked<Node>, Blank>) {
    action(node.hijack())
}
```

**Why this works:**

- Rust allows returning borrowed references → requires lifetime annotations (`'a`, `'b`, etc.)
- RazorForge forbids returning borrowed tokens → no lifetime annotations needed
- Same memory safety, simpler language

**What CAN be returned:**

- Owned entities (`Node`)
- Long-lived handles (`Shared<T>`, `Tracked<T>`)
- Copied data (records, primitives)
- Containers (`List<T>`, etc.)

**What CANNOT be returned:**

- `Viewed<T>` (temporary read access)
- `Hijacked<T>` (temporary write access)

## The Invalidation Principle

**Every token creation invalidates the source:**

```razorforge
let obj = get_node()        # obj links to node

# Creating shared handle invalidates obj:
let r = obj.share()        # obj becomes deadref

# obj.value = 42            # ERROR: obj is invalidated!
```

This prevents bypassing the memory safety system – you can't have both direct access and wrapped access simultaneously.

## Core Operations

```razorforge
# Creating floating entities
public routine __create__() -> Node {
    return Node(42)  # entity exists, floating, no links
}

# Establishing first link
let mine = Node()  # 'mine' points to the floating entity

# Creating tokens (each invalidates source)
let shared = mine.share()      # mine invalidated, shared points through RC wrapper
let weak = shared.track()      # Tracked<Node> - weak ref to shared

# Using weak references
when weak.try_recover() {
    is none => show("Dropped")
    else strong => {
        # strong is Shared<Node>
        strong.value = 100
    }
}

# Container operations
let list: List<Node> = List()
list.add_last(steal node)            # node moved in, becomes deadref
let out = list.remove_last!()            # moved back out
```

## Shared/Tracked Handles

**Single-threaded types (5 types):**

```razorforge
# Owned (no wrapper needed)
Node  # Direct ownership when caught or in containers

# Temporary Access (entities only)
Viewed<T>       # Read-only access (from `.view()` on entity)
Hijacked<T>     # Exclusive access (from `.hijack()` on entity)

# Long-Lived Reference Counting
Shared<T>       # RC wrapped link with direct access (from `.share()`)
Tracked<T>      # Weak reference to Shared (from `.track()` on Shared)

# Unsafe Raw Pointer (in danger! blocks only)
Snatched<T>     # Raw pointer (from `.snatch()` - use with `reveal_as<T>()`)
```

## The Floating Entity Rule

**routines can only return floating (unwrapped) entities or shared handles**, never temporary tokens:

```razorforge
# ✅ ALLOWED - Returns floating entity
public routine __create__() -> Node {
    return Node(42)  # entity floats out, waiting for a link
}

# ✅ ALLOWED - Returns shared handles
public routine __create__() -> Shared<Node> {
    return Node(42).share()  # Regular routines CAN return shared handles
}

# ❌ FORBIDDEN - Cannot return temporary tokens
routine get_view(node: Node) -> Viewed<Node> {
    return node.view()  # COMPILER ERROR: Cannot return Viewed<T>
}

# ✅ CORRECT - Return the value, not the token
routine get_value(node: Node) -> S32 {
    return node.hijack().value  # Return the VALUE, not the token
}
```

## Memory Operation Matrix

| From ↓ To →           | transferred | share 🟢       | track 🟤       | snatch ⚠️ (danger!) |
|-----------------------|-------------|----------------|----------------|---------------------|
| **Entity (floating)** | ✅ Container | ✅              | ❌              | ❌                   |
| **Shared 🟢**         | ❌           | ✅ Inc RC       | ✅ → Tracked<T> | ✅ → Snatched<T>     |
| **Tracked<T> 🟤**     | ❌           | ✅ Via recover! | ✅ Clone weak   | ❌                   |
| **Snatched<T> ⚠️**    | ⚠️ Unsafe   | ⚠️ reveal_as   | ❌              | N/A                 |

**Key points:**

* `track()` on `Shared<T>` produces `Tracked<T>` (single param = single-threaded)
* `try_recover()` on `Tracked<T>` returns `Maybe<Shared<T>>`
* Weak references wrap the strong reference type, not the inner data

**Note on Temporary Tokens:** `Viewed<T>` and `Hijacked<T>` are temporary tokens (created via
`.view()`/`.hijack()` methods on entities). They cannot be returned from routines and thus don't appear in
this matrix. They exist only within the current scope and cannot be converted to other token types.

**Temporary Token Creation:**

| Source           | `.view()` produces | `.hijack()` produces |
|------------------|--------------------|----------------------|
| **Owned entity** | `Viewed<T>`        | `Hijacked<T>`        |

**Note**: All transitions (except incrementing RC on Shared or cloning Tracked) invalidate the source.

## Common Patterns

### Building Reference-Counted Data Structures

```razorforge
entity Node {
    var value: S32,
    var next: Shared<Node>?,
    var prev: Tracked<Node>?  # Weak to prevent cycles
}

routine link_two_nodes(n1: Shared<Node>, n2: Shared<Node>) {
    n1.next = n2
    n2.prev = n1.track()  # Tracked<Node> - weak back-reference
}
```

### Working with Containers

```razorforge
# Owned container - moves values
routine process_list() -> List<Node> {
    let list: List<Node> = List()

    let n1 = Node(1)
    list.add_last(steal n1)  # n1 moved in, becomes deadref

    let n2 = Node(2)
    list.add_last(steal n2)  # n2 moved in, becomes deadref

    return list  # Return whole list
}

# Reference-counted container - for multiple access
routine shared_cache() -> Dict<ValueText<64>, Shared<Document>> {
    let cache = Dict()

    let key: ValueText<64> = "report"
    let doc = Document()

    cache.insert(key, doc.share())  # Both shared
    # key and doc are now deadref, access through cache

    return cache
}
```

### Borrowing for Function Parameters

Since RazorForge forbids direct aliasing, **use .hijack() method to borrow:**

```razorforge
# Function that takes a borrow
routine print_data(d: Hijacked<Data>) {
    show(d.value)
}

let data = Data(value: 42)

# ❌ FORBIDDEN - No auto-borrow or & operator
print_data(&data)          # ERROR: No such syntax
print_data(borrow(data))   # ERROR: No such function

# ✅ CORRECT - Use .hijack() method
print_data(data.hijack())  # Explicit borrow
```

## No Partial Access

Entities maintain validity as a whole – you cannot view/hijack individual fields:

```razorforge
entity Person {
    var first_name: Text
    var last_name: Text
}

let p = Person("John", "Doe")

# ERROR: Cannot access individual fields
# p.first_name.view()  # ERROR: Field access doesn't produce viewable entity
# p.first_name.hijack()  # ERROR: Same

# Correct: Access whole entity, then access fields
show(p.view().first_name)  # Read through whole entity view

p.hijack().first_name = "Jane"  # Modify through whole entity hijack
```

This maintains entity invariants established by constructors.

## Inline Equivalency

Non-usurping routines preserve tokens through inline equivalency:

```razorforge
routine process(h: Hijacked<Node>) {
    h.value = 42
}

let node = Node(42)

# Using scoped syntax
hijacking node as h {
    process(h)  # h still valid - not consumed
    use(h)      # Can still use h
}

# This is equivalent to inlining:
hijacking node as h {
    { h.value = 42 }  # Inlined body
    use(h)            # Of course h is still valid!
}
```

Only usurping routines transfer ownership.

## Design Philosophy and Comparisons

For an in-depth discussion of RazorForge's design philosophy, how it compares to other languages (Rust, C++, Swift), and
why the memory model works the way it does, see [RazorForge Design Philosophy](RazorForge-Design-Philosophy).

**Key philosophical points:**

- **No lifetime annotations needed** - Forbidding reference returns eliminates lifetime complexity
- **Explicit type separation** - `record`/`resident`/`entity` keywords make semantics clear
- **Invalidation principle** - Every operation invalidates its source, preventing confusion
- **Named memory spaces** - `temporary`/`dynamic`/`persistent` instead of generic heap/stack
- **Theatrical operations** - Every memory operation is visible (`.view()`, `.hijack()`, `.share()`)

## Summary

RazorForge's single-threaded memory model provides:

✅ **Complete** — 5 types covering all access patterns:

- **Temporary access**: `Viewed<T>`, `Hijacked<T>` (via `.view()`/`.hijack()` methods, cannot be returned)
- **Long-lived**: `Shared<T>` (direct access), `Tracked<T>` (weak refs)
- **Unsafe**: `Snatched<T>` (raw pointer from `.snatch()` in `danger!`)

✅ **Explicit** — Every memory operation is visible (`.view()`, `.hijack()`, `steal`, `.share()`)
✅ **No lifetimes** — Tokens cannot be returned, eliminating lifetime annotations entirely
✅ **Automatic cleanup** — Tokens go out of scope, source becomes usable again
✅ **Clear semantics** — Invalidation principle prevents confusion
✅ **Direct access for Shared** — No view/hijack needed for `Shared<T>`
✅ **Escape hatch** — Raw pointers available when needed

**The Heist Theme**: Memory management as a coordinated heist — view the target, hijack control, share the loot,
track it, or just snatch it raw!

**For multi-threaded programming** with `Shared<T, Policy>`, `Tracked<T, Policy>`, `inspecting`/`seizing`
syntax,
see [RazorForge Concurrency Model](RazorForge-Concurrency-Model).

---

## See Also

**Memory System (Core)**

- **[Compiler Analysis](RazorForge-Compiler-Analysis)** - Mutation & Migratable inference (read next)
- **[Design Philosophy](RazorForge-Design-Philosophy)** - Why RazorForge chose this model
- **[Containers & Iterators](RazorForge-Containers-And-Iterators)** - R/RW/RWM permissions in practice
- **[Memory Access Rules](RazorForge-Memory-Access-Rules)** - Detailed access rules
- **[Concurrency Model](RazorForge-Concurrency-Model)** - Multi-threaded memory sharing

**Related Types**

- **[Entities](RazorForge-Entities)** - Dynamic reference types using this model
- **[Residents](RazorForge-Residents)** - Fixed-size reference types
- **[Collections](RazorForge-Collections)** - Container types with memory model
