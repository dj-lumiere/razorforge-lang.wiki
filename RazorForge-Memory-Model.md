# RazorForge Memory Model (Single-threaded)

## Overview

This document covers **single-threaded memory management** in RazorForge. For multi-threaded concurrency,
see [RazorForge Concurrency Model](RazorForge-Concurrency-Model).

**Single-threaded Core Types (5 types + syntax):**

**Scoped access (for entities/residents):**

- **`Viewed<T>`** - Read-only scoped access (from `viewing`)
- **`Hijacked<T>`** - Exclusive scoped access (from `hijacking`)

**Long-lived references:**

- **`Retained<T>`** - Reference counted ownership (Rc, from `retain!()`) - direct access allowed
- **`Tracked<Retained<T>>`** - Weak references to Retained (from `track!()` on Retained)

**Unsafe raw access:**

- **`Snatched<T>`** - Raw pointer (from `snatch()` in `danger` blocks)

**Parser syntax:** `viewing`, `hijacking`

For multi-threaded concurrency (`Shared<T, Policy>`, `Tracked<Shared<T, Policy>>`, `Observed<T>`, `Seized<T>` via `observing`/`seizing` syntax),
see [RazorForge Concurrency Model](RazorForge-Concurrency-Model).

---

## Table of Contents

- [The Story of Memory](#the-story-of-memory)
- [Core Concept: Links, Not Ownership](#core-concept-links-not-ownership)
- [Scoped Access: viewing and hijacking](#scoped-access-viewing-and-hijacking)
- [Access Token Types](#access-token-types)
- [The Invalidation Principle](#the-invalidation-principle)
- [Container Semantics](#container-semantics)
- [Core Operations](#core-operations)
- [Wrapper Types](#wrapper-types)
- [The Floating Entity Rule](#the-floating-entity-rule)
- [Memory Operation Matrix](#memory-operation-matrix)
- [Common Patterns](#common-patterns)
- [Container Element Access](#container-element-access)
- [No Partial Access](#no-partial-access)
- [Inline Equivalency](#inline-equivalency)
- [Philosophy: Why This Works](#philosophy-why-this-works)
- [Ownership Model: RazorForge vs Rust/C++](#ownership-model-razorforge-vs-rustc)
- [Comparison with Other Languages](#comparison-with-other-languages)
- [Summary](#summary)

---

## The Story of Memory

RazorForge single-threaded memory management follows a simple narrative:

1. **Recipes create floating entities** - exist in memory but no one has a link to them
2. **First person establishes a link** - "catching" creates a symbolic link (pointer) to the entity
3. **Creating tokens invalidates source** - each token transformation breaks the previous link
4. **Out of scope = everything dies** - links severed, entities destroyed, no questions asked

The `!` suffix marks operations that can crash/panic on invalid use - these are the "dangerous" actions in our story.

## Core Concept: Links, Not Ownership

When you "catch" a floating entity, you're not taking possession - you're establishing a symbolic link to it:

```razorforge
public recipe __create__() -> Node {
    return Node(42)  # entity exists in memory, floating (no links yet)
}

let mine = Node()  # 'mine' establishes first link to the floating entity
                   # NOT moving/copying, just creating a pointer
```

## Scoped Access: `viewing` and `hijacking`

RazorForge provides **scoped statement syntax** for safe, temporary access to entities and residents:

### `viewing` — Scoped Read-Only Access

**Syntax:** `viewing <object> as <handle> { ... }`

```razorforge
viewing logger as v {
    show(v.to_text())
    show(v.log_count)
} # Access released automatically
```

**Properties:**

- ✅ Read-only access
- ✅ Can be copied (e.g., `f(v, v)` is allowed)
- ✅ Multiple viewers can coexist
- ✅ Works on `resident` and `entity` only
- ✅ Can downgrade from `hijacking`

**Returns:** `Viewed<T>` token

### `hijacking` — Scoped Exclusive Access (Single-threaded)

**Syntax:** `hijacking <object> as <handle> { ... }`

```razorforge
hijacking logger as h {
    h.log("Event")
    h.log_count += 1
} # Exclusive access released automatically
```

**Properties:**

- ✅ Exclusive write access (single-threaded only)
- ❌ Cannot be copied (e.g., `f(h, h)` is an error - violates uniqueness)
- ❌ No other access allowed while hijacked
- ✅ Works on `resident` and `entity` only

**Returns:** `Hijacked<T>` token

### Scoped Access Rules

1. **Scoped statements** - Use `viewing`/`hijacking` syntax, NOT method calls
2. **Uniqueness** - `Hijacked<T>` cannot be copied (pass same token twice is error)
3. **Copyable** - `Viewed<T>` CAN be copied (pass same token multiple times is safe)
4. **Whole object access** - Must access entire object, not individual fields
5. **Downgrade allowed** - Can create `viewing` from within `hijacking`
6. **No promotion** - Cannot convert scoped tokens to `Shared`
7. **No double borrow** - `Hijacked<T>` handles cannot be re-hijacked

### Example: Both Scoped Access Patterns

```razorforge
entity Counter {
    value: s32
}

# Single-threaded access
let counter = Counter(value: 0)

viewing counter as v {
    show(v.value)  # Read-only
}

hijacking counter as h {
    h.value += 1  # Mutable, single-threaded

    # Can downgrade to read-only
    viewing h as v {
        show(v.value)
    }
}
```

---

## Access Token Types

RazorForge provides **three categories** of single-threaded access tokens:

### Scoped Tokens (Temporary, Cannot Escape Scope)

These are created by scoped statements on entities/residents and cannot be stored or returned:

- 👁️ **`Viewed<T>`** - Read-only access (from `viewing` on entity/resident)
- ✋ **`Hijacked<T>`** - Exclusive access (from `hijacking` on entity/resident)

**Properties:**

- ✅ Automatic lifetime management
- ✅ Cannot escape scope
- ✅ Cannot be stored in fields
- ✅ Compile-time enforced
- ✅ Zero runtime overhead

### Long-Lived Tokens (Can Be Stored/Returned)

These are created by token methods and invalidate the source:

- 🟢 **`Retained<T>`** (from `retain!`) - Reference counted ownership with direct access (Rc)
- 🟤 **`Tracked<Retained<T>>`** (from `track!`) - Weak observer to Retained (doesn't prevent destruction)

**Properties:**

- ✅ Can be stored in fields
- ✅ Can be returned from functions
- ✅ Reference counted (for Retained), weak reference (for Tracked)
- ✅ Direct field access (for Retained)
- ⚠️ Invalidates source

**Note:** `Retained<T>` allows direct field mutation - no scoped access needed:

```razorforge
let retained = node.retain!()
retained.value = 10  # Direct access, no viewing/hijacking required
```

**Tracked usage:**
```razorforge
let retained = node.retain!()
let weak = retained.track!()  # Tracked<Retained<Node>>

when weak.try_recover() {
    is None => show("Node was deallocated"),
    else strong => {
        # strong is Retained<Node>
        strong.value = 42
    }
}
```

### Unsafe Raw Pointers

These bypass all safety mechanisms:

- ⚠️ **`Snatched<T>`** (from `snatch()` in `danger` blocks) - Raw pointer with no safety checks

**Properties:**

- ⚠️ No lifetime checking
- ⚠️ No borrow checking
- ⚠️ Can only be created in `danger` blocks
- ⚠️ Undefined behavior if used incorrectly

**Key Differences:**

| Aspect           | Scoped Tokens                   | Long-Lived Tokens                           | Unsafe Raw             |
|------------------|---------------------------------|---------------------------------------------|------------------------|
| **Creation**     | `viewing`/`hijacking` on entity | `retain!` → Retained, `track!` → Tracked    | `snatch()` in `danger` |
| **Lifetime**     | Scope-bound only                | Can be stored/returned                      | Manual                 |
| **Checking**     | Compile-time                    | Reference counted (RC for Retained, Weak)   | None                   |
| **Invalidation** | No (temporary borrow)           | Yes (source becomes deadref)                | N/A                    |
| **Safety**       | ✅ Always safe                   | ✅ Safe (RC/Weak)                            | ⚠️ Unsafe              |
| **Use Case**     | Temporary access to entities    | Persistent references, cycle prevention     | FFI, low-level         |

## The Invalidation Principle

**Every token creation invalidates the source:**

```razorforge
let obj = get_node()        # obj links to node

# Creating retained token invalidates obj:
let r = obj.retain!()       # obj becomes deadref

# obj.value = 42            # ERROR: obj is invalidated!
```

This prevents bypassing the memory safety system - you can't have both direct access and wrapped access simultaneously.

## Container Semantics

### Containers Own Their Contents By Default

**Containers move values in and out:**

```razorforge
# Default: containers OWN their contents
let list: List<Node> = List()
let node = Node(42)
list.push(node)          # node moved into list, becomes deadref
# node.value = 10        # ERROR: node is dead

let retrieved = list.pop()  # Moves back out, you own it again
retrieved.value = 10        # OK: now valid
```

### No Lifetime Issues

Since moved entities become deadrefs, there are no lifetime problems:

- Original reference is invalidated
- Container fully owns the entity
- Can only retrieve by moving out (pop, remove, etc.)

### Explicit Reference Counting When Needed

```razorforge
# For reference-counted access, use Retained<T> explicitly
let list: List<Retained<Node>> = List()
let node = Node(42)
let retained = node.retain!()  # node invalidated
list.push(retained)            # Retained reference added
# Can still access through list
```

### Dict Key Semantics

Dict keys must be Hashable:

```razorforge
# Option 1: Copyable keys (primitives, records)
let dict: Dict<s32, Node> = Dict()
dict.insert(42, node)  # Key copied, value moved

# Option 2: Retained keys for entities
let dict: Dict<Retained<Text<letter>>, Node> = Dict()
let key: Text<letter> = "hello"
dict.insert(key.retain!(), node)  # Key retained, value moved
```

### Nested Container Types

```razorforge
# Owned list in dict
Dict<s32, List<Node>>  # Dict owns Lists, Lists own Nodes

# Reference-counted structures
Dict<Retained<Text>, Retained<List<Retained<Node>>>>  # Everything reference-counted

# Mixed ownership
Dict<s32, Retained<List<Node>>>  # Dict owns retained lists that own nodes
```

## Core Operations

```razorforge
# Creating floating entities
public recipe __create__() -> Node {
    return Node(42)  # entity exists, floating, no links
}

# Establishing first link
let mine = Node()  # 'mine' points to the floating entity

# Creating tokens (each invalidates source)
let retained = mine.retain!()      # mine invalidated, retained points through RC wrapper
let weak = retained.track!()       # Tracked<Retained<Node>> - weak ref to retained

# Using weak references
when weak.try_recover() {
    is None => show("Dropped"),
    else strong => {
        # strong is Retained<Node>
        strong.value = 100
    }
}

# Taking back ownership (when safe)
let stolen = retained.steal!()  # retained invalidated, direct link restored (if RC=1)

# Container operations
let list: List<Node> = List()
list.push(node)                 # node moved in, becomes deadref
let out = list.pop()            # moved back out
```

## Wrapper Types

**Single-threaded types (5 types):**

```razorforge
# Owned (no wrapper needed)
Node  # Direct ownership when caught or in containers

# Scoped Access (entities/residents only)
Viewed<T>              # Read-only scoped access (from `viewing` on entity/resident)
Hijacked<T>            # Exclusive scoped access (from `hijacking` on entity/resident)

# Long-Lived Reference Counting
Retained<T>            # RC wrapped link with direct access (from `retain!()`)
Tracked<Retained<T>>   # Weak reference to Retained (from `track!()` on Retained)

# Unsafe Raw Pointer
Snatched<T>            # Raw pointer (from `snatch()` in `danger` blocks)
```

## The Floating Entity Rule

**Recipes can only return floating (unwrapped) entities or retained tokens**, never exclusive tokens:

```razorforge
# ✅ ALLOWED - Returns floating entity
public recipe __create__() -> Node {
    return Node(42)  # entity floats out, waiting for a link
}

# ✅ ALLOWED - Returns retained tokens
public recipe __create__() -> Retained<Node> {
    return Node(42).retain!()  # Regular recipes CAN return retained tokens
}

# ❌ FORBIDDEN - Cannot return from within scoped blocks
recipe get_value(node: Node) -> s32 {
    hijacking node as h {
        return h.value  # COMPILER ERROR: Cannot return from within scoped block!
                        # Scoped handles cannot escape, and early returns are forbidden
    }
}

# ✅ CORRECT - Compute value, then return after block
recipe get_value(node: Node) -> s32 {
    var result: s32
    hijacking node as h {
        result = h.value  # Store value in outer scope
    }
    return result  # Return after block exits
}
```

## Memory Operation Matrix

| From ↓ To →                 | transferred | steal!    | retain! 🟢  | track! 🟤                     | snatch() ⚠️ |
|-----------------------------|-------------|-----------|-------------|-------------------------------|-------------|
| **Owned**                   | ✅ Container | ✅         | ✅           | ❌                             | ✅ (danger)  |
| **Retained 🟢**             | ❌           | ✅*        | ✅ Inc RC    | ✅ → Tracked<Retained<T>>      | ✅ (danger)  |
| **Tracked<Retained<T>> 🟤** | ❌           | ❌         | ✅ Via try_  | ✅ Clone weak                  | ❌           |
| **Snatched ⚠️**             | ⚠️ Unsafe   | ⚠️ Unsafe | ⚠️ Unsafe   | ❌                             | ✅           |

*Only when RC = 1

**Key points:**
* `track!()` on `Retained<T>` produces `Tracked<Retained<T>>` (explicit wrapping)
* `try_recover()` on `Tracked<Retained<T>>` returns `Maybe<Retained<T>>`
* Weak references wrap the strong reference type, not the inner data

**Note on Scoped Tokens:** `Viewed<T>` and `Hijacked<T>` are scope-bound only (created via
`viewing`/`hijacking` statements on entities/residents). They cannot be created via functions and thus don't appear in
this matrix. They exist
only within their scoped block and cannot be converted to other token types.

**Scoped Token Creation:**

| Source                    | `viewing` produces | `hijacking` produces |
|---------------------------|--------------------|----------------------|
| **Owned entity/resident** | `Viewed<T>`        | `Hijacked<T>`        |

**Note**: All transitions (except incrementing RC on Retained or cloning Tracked) invalidate the source.

## Common Patterns

### Building Reference-Counted Data Structures

```razorforge
entity Node {
    value: s32,
    next: Retained<Node>?,
    prev: Tracked<Retained<Node>>?  # Weak to prevent cycles
}

recipe link_two_nodes(n1: Retained<Node>, n2: Retained<Node>) {
    n1.next = n2
    n2.prev = n1.track!()  # Tracked<Retained<Node>> - weak back-reference
}
```

### Working with Containers

```razorforge
# Owned container - moves values
recipe process_list() -> List<Node> {
    let list: List<Node> = List()

    let n1 = Node(1)
    list.push(n1)  # n1 moved in, becomes deadref

    let n2 = Node(2)
    list.push(n2)  # n2 moved in, becomes deadref

    return list  # Return whole list
}

# Reference-counted container - for multiple access
recipe retained_cache() -> Dict<Retained<Text<letter>>, Retained<Document>> {
    let cache = Dict()

    let key: Text<letter> = "report"
    let doc = Document()

    cache.insert(key.retain!(), doc.retain!())  # Both retained
    # key and doc are now deadref, access through cache

    return cache
}
```

### Borrowing for Function Parameters

Since RazorForge forbids direct aliasing, **all borrowing must use scoped constructs:**

```razorforge
# Function that takes a borrow
recipe print_data(d: Hijacked<Data>) {
    show(d.value)
}

let data = Data(value: 42)

# ❌ FORBIDDEN - No auto-borrow or & operator
print_data(&data)       # ERROR: No such syntax
print_data(borrow(data)) # ERROR: No such function

# ✅ CORRECT - Use hijacking scope (ONLY way to borrow)
hijacking data as borrowed {
    print_data(borrowed)  # borrowed is Hijacked<Data>
}
```

## Container Element Access

Elements in containers cannot be individually accessed with scoped statements:

```razorforge
let list: List<Node> = [Node(1), Node(2), Node(3)]

# ERROR: Can't view/hijack element in place
# viewing list[0] as v { ... }
# hijacking list[0] as h { ... }

# Option 1: Remove from container first
let elem = list.pop()
hijacking elem as h {
    h.value = 42
}

# Option 2: Access the entire container
hijacking list as h {
    h[0].value = 42  # Modify through container
}

viewing list as v {
    show(v[0].value)  # Read through container
}
```

## No Partial Access

Entities and residents maintain validity as a whole - you cannot view/hijack individual fields:

```razorforge
entity Person {
    var first_name: Text
    var last_name: Text
}

let p = Person("John", "Doe")

# ERROR: Cannot access individual fields
# viewing p.first_name as v { ... }
# hijacking p.first_name as h { ... }

# Correct: Access whole entity
viewing p as v {
    show(v.first_name)  # Read through whole entity
}

hijacking p as h {
    h.first_name = "Jane"  # Modify through whole entity
}
```

This maintains entity invariants established by constructors.

## Inline Equivalency

Non-usurping recipes preserve tokens through inline equivalency:

```razorforge
recipe process(h: Hijacked<Node>) {
    h.value = 42
}

let node = Node(42)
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

Only usurping recipes transfer ownership.

## Philosophy: Why This Works

### No Lifetime Annotations Needed

By forbidding reference returns from recipes, we eliminate the entire category of lifetime problems:

- Can't return reference to local variable ✓
- Can't create dangling references ✓
- Can't have complex lifetime relationships ✓

### Containers as Owners

Containers are just another form of ownership:

- Moving into container invalidates source (deadref)
- No lifetime issues because the original is dead
- Must explicitly use `Retained<T>` for reference-counted access

### Theatrical Memory Management

Every operation is dramatic and visible:

- **steal!** - Taking back what's yours
- **retain!** - Keeping your reference
- **track!** - Following from a distance

### Clear Mental Model

1. Entities float until linked
2. Choose your token type (invalidates the source)
3. Containers own by default (move semantics)
4. Everything dies at the scope end

### The Invalidation Principle

Every memory operation (except creating multiple readers/watchers) invalidates its source. This ensures:

- No bypassing wrapper protections
- No mixed access patterns
- Clear ownership at all times
- No accidental aliasing

## Ownership Model: RazorForge vs Rust/C++

### Understanding Ownership Transfer

**Key insight:** Both RazorForge and Rust use **handle copying + source invalidation**, but RazorForge provides clearer
semantics through explicit type separation.

### The Three-Type System

RazorForge distinguishes between three fundamental data organization patterns:

| Type       | Semantics | Size    | Memory Space         | Access Method |
|------------|-----------|---------|----------------------|---------------|
| `record`   | Value     | Fixed   | Temporary preferred  | Direct        |
| `resident` | Reference | Fixed   | Persistent preferred | Via handle    |
| `entity`   | Reference | Dynamic | Dynamic              | Via handle    |

**This memory model (and concurrency model) applies specifically to reference types: `resident` and `entity`.**

### Rust's Conflated Approach

Rust does not separate these concepts clearly:

```rust
// Same `struct` syntax, different semantics depending on usage
struct Point { x: f32, y: f32 }

let p1 = Point { x: 1.0, y: 2.0 };  // Stack-allocated, value semantics
let p2 = p1;  // Bitwise copy

let boxed = Box::new(Point { x: 1.0, y: 2.0 });  // Heap-allocated, reference semantics
let moved = boxed;  // Moves the Box handle, invalidates source
```

**Result:** Same type (`struct`) can have either value or reference semantics depending on wrapper type.

### RazorForge's Explicit Separation

```razorforge
# Value type - always copied
record Point { x: f32, y: f32 }
let p1 = Point(x: 1.0, y: 2.0)
let p2 = p1  # Always copies

# Reference type (fixed size) - handle-based
resident Logger { var count: s32 }
global var logger = Logger(count: 0)
# Must use scoped access or tokens

# Reference type (dynamic size) - handle-based
entity Node { var value: s32 }
let node = Node(value: 42)
let retained = node.retain!()  # Explicit token creation
```

**Result:** Type keyword determines semantics. No ambiguity.

### How Ownership Transfer Works

Both systems use **handle copying + source invalidation**, but with different terminology:

#### Rust: "Move Semantics"

```rust
let vec = vec![1, 2, 3];
let moved = vec;  // Copies Vec handle (ptr, len, cap), invalidates 'vec'
// vec is now unusable
```

**What happens:**

1. `Vec`'s control structure (3 words: pointer, length, capacity) is **copied** to `moved`
2. Source `vec` is **invalidated** by compiler (marked as moved-from)
3. Heap data doesn't move, but the ownership handle does

#### RazorForge: "Handle Copying + Link Invalidation"

```razorforge
let node = Node(value: 42)
let retained = node.retain!()  # Copies handle into Retained<T> wrapper, invalidates node
# node is now deadref
```

**What happens:**

1. Entity handle (pointer to dynamic space) is **copied** into `Retained<T>` RC wrapper
2. Source `node` link is **invalidated** (becomes deadref)
3. Entity data doesn't move, stays at same location in dynamic space

### Key Similarities

| Aspect                  | Rust                       | RazorForge                           |
|-------------------------|----------------------------|--------------------------------------|
| **Ownership handle**    | Copied                     | Copied                               |
| **Source state**        | Invalidated (moved-from)   | Invalidated (deadref)                |
| **Data location**       | Stays in place (heap data) | Stays in place (dynamic space)       |
| **Container insertion** | Copies into container      | Transfers handle, invalidates source |

### Key Differences

| Aspect              | Rust                                           | RazorForge                              |
|---------------------|------------------------------------------------|-----------------------------------------|
| **Type separation** | Conflated (struct for all)                     | Explicit (`record`/`resident`/`entity`) |
| **Terminology**     | "Move" (misleading)                            | "Invalidation" (accurate)               |
| **Value types**     | Any struct with `Copy` trait can be value type | Only `record` has value semantics       |
| **Reference types** | Requires wrappers (`Box`, `Rc`, `Arc`)         | Built into `resident` and `entity`      |
| **Scope of model**  | Applies to all types                           | Applies to reference types only         |

### Container Semantics

Both languages transfer ownership into containers:

**Rust:**

```rust
let mut vec = Vec::new();
let node = Node { value: 42 };
vec.push(node);  // Copies Node into vec's buffer, invalidates 'node'
```

**RazorForge:**

```razorforge
let list: List<Node> = List()
let node = Node(value: 42)
list.push(node)  # Transfers handle to list, node becomes deadref
```

**Same mechanism:** Handle copied, source invalidated, container owns the data.

### Why RazorForge's Approach Is Clearer

**Problem with "move semantics" terminology:**

- ❌ Implies data relocation (misleading)
- ❌ Obscures the actual mechanism (handle copying)
- ❌ Creates confusion about what "moves"

**RazorForge's solution:**

- ✅ Explicit type separation (`record` vs `resident` vs `entity`)
- ✅ Accurate terminology ("invalidation," "link breaking")
- ✅ Memory model applies only to reference types
- ✅ Clear mental model: handles are copied, links are invalidated

### Practical Example: Building a Linked List

**Rust (conflated approach):**

```rust
struct Node {
    value: i32,
    next: Option<Box<Node>>,  // Need Box wrapper for heap allocation
}

let node1 = Node { value: 1, next: None };
let node2 = Node { value: 2, next: Some(Box::new(node1)) };
// node1 moved into Box, then into node2
```

**RazorForge (explicit approach):**

```razorforge
entity Node {
    value: s32,
    next: Retained<Node>?  # Retained wrapper for reference counting
}

let node1 = Node(value: 1, next: None)
let node2 = Node(value: 2, next: node1.retain!())
# node1 invalidated, node2 has retained reference
```

### Memory Spaces: A Key Distinction

RazorForge uses **named memory spaces** instead of generic "heap/stack":

| Space        | Purpose                        | Allocation           |
|--------------|--------------------------------|----------------------|
| `temporary`  | Short-lived values (stack)     | Compile-time (stack) |
| `dynamic`    | Runtime objects (heap-like)    | Runtime (allocator)  |
| `persistent` | Global state (static/BSS-like) | Compile-time         |

**Records:** Live in `temporary` (unless embedded in `entity`/`resident`)
**Residents:** Live in `persistent` (global) or `dynamic` (local)
**Entities:** Always live in `dynamic`

This explicit space model makes allocation behavior predictable.

## Comparison with Other Languages

| Feature                  | RazorForge (Reference Types)         | Rust                            | C++                   | Swift                 |
|--------------------------|--------------------------------------|---------------------------------|-----------------------|-----------------------|
| **Type Separation**      | Explicit (record/resident/entity)    | Conflated (struct + wrappers)   | Conflated             | Conflated             |
| **Ownership Transfer**   | `steal!()` explicit                  | Move (implicit)                 | Move (often implicit) | Value/Reference types |
| **Source Invalidation**  | Always explicit (deadref)            | Sometimes implicit (moved-from) | Never                 | Never                 |
| **Container Semantics**  | Handle transfer + invalidation       | Move by default                 | Copy/Move varies      | Copy/Reference        |
| **Mutable Borrow**       | `hijacking` → `Hijacked<T>`          | `&mut T`                        | `T&` or `T*`          | `inout`               |
| **Immutable Borrow**     | `viewing` → `Viewed<T>`              | `&T`                            | `const T&`            | `let` binding         |
| **Reference Counting**   | `retain!()` → `Retained<T>`          | `Rc<RefCell<T>>`                | `shared_ptr`          | `class` (ARC)         |
| **Weak References**      | `track!()` → `Tracked<T>`            | `Weak<T>`                       | `weak_ptr`            | `weak`                |
| **Lifetime Annotations** | ❌ Not needed!                        | ✅ Required                      | ❌ None                | ❌ None                |
| **Memory Safety**        | Compile-time + runtime               | Compile-time                    | Manual                | Runtime (ARC)         |
| **Memory Spaces**        | Named (temporary/dynamic/persistent) | Generic (stack/heap)            | Generic (stack/heap)  | Generic (stack/heap)  |

## Summary

RazorForge's single-threaded memory model provides:

✅ **Complete** - 5 types covering all access patterns:

- **Scoped access**: `Viewed<T>`, `Hijacked<T>` (entities/residents only)
- **Long-lived**: `Retained<T>` (direct access), `Tracked<Retained<T>>` (weak refs)
- **Unsafe**: `Snatched<T>`

✅ **Explicit** - Every memory operation is visible
✅ **No lifetimes** - Prevented by design through no-alias rule
✅ **Scoped safety** - Automatic cleanup via `viewing`/`hijacking`
✅ **Clear semantics** - Invalidation principle prevents confusion
✅ **Direct access for Retained** - No scoping needed for `Retained<T>`
✅ **Escape hatch** - Raw pointers available when needed

**The Heist Theme**: Memory management as a coordinated heist - view the target, hijack control, retain your share, track the loot, or just snatch it raw!

**For multi-threaded programming** with `Shared<T, Policy>`, `Tracked<Shared<T, Policy>>`, `observing`/`seizing` syntax,
see [RazorForge Concurrency Model](RazorForge-Concurrency-Model).
