# RazorForge Memory Model (Single-threaded)

## Overview

This document covers **single-threaded memory management** in RazorForge. For multi-threaded concurrency,
see [RazorForge Concurrency Model](RazorForge-Concurrency-Model).

**Two access models:**

**Entities (local/heap):**

- **`.view()`** → `Viewed<T>` – Read-only temporary access (source preserved)
- **`.hijack()`** → `Hijacked<T>` – Exclusive temporary access (source preserved)
- **`.consume()`** – Ownership transfer (source becomes deadref)

**Residents (global only):**

- **Direct access** – No tokens needed for single-threaded access
- For multi-threaded: wrap in `Shared<T, Policy>` and use `inspecting`/`seizing`

**Long-lived references (entities only):**

- **`Retained<T>`** – Reference counted ownership (Rc, from `.retain()`) - direct access allowed
- **`Tracked<Retained<T>>`** – Weak references to Retained (from `.track()` on Retained)

**Unsafe raw access:**

- **`Snatched<T>`** – Raw memory access (from `.snatch!()` in `danger!` blocks)

**Key rules:**

- `Viewed<T>` and `Hijacked<T>` tokens **cannot be returned** from routines (no lifetime annotations needed)
- `.view()`/`.hijack()` **preserve the source** – entity is usable again when token dies
- `.consume()` **kills the source** – entity becomes deadref permanently

For multi-threaded concurrency (`Shared<T, Policy>`, `Tracked<Shared<T, Policy>>`, `Inspected<T>`, `Seized<T>` via
`inspecting`/`seizing` scoped syntax),
see [RazorForge Concurrency Model](RazorForge-Concurrency-Model).

---

## Table of Contents

- [The Story of Memory](#the-story-of-memory)
- [Core Concept: Links, Not Ownership](#core-concept-links-not-ownership)
- [Temporary Access: .view() and .hijack()](#temporary-access-view-and-hijack-entities-only)
- [The No-Return Rule](#the-no-return-rule)
- [Access Token Types](#access-token-types)
- [The Invalidation Principle](#the-invalidation-principle)
- [Container Semantics](#container-semantics)
- [Core Operations](#core-operations)
- [Wrapper Types](#wrapper-types)
- [The Floating Entity Rule](#the-floating-entity-rule)
- [Memory Operation Matrix](#memory-operation-matrix)
- [Common Patterns](#common-patterns)
- [Container Element Access](#container-element-access)
- [Compiler Analysis](#compiler-analysis)
- [Containers and Iteration](#containers-and-iteration)
- [No Partial Access](#no-partial-access)
- [Inline Equivalency](#inline-equivalency)
- [Design Philosophy and Comparisons](#design-philosophy-and-comparisons)
- [Summary](#summary)

**Related Documentation:**

- [RazorForge Compiler Analysis](RazorForge-Compiler-Analysis) - Method mutation and migratable inference
- [RazorForge Containers And Iterators](RazorForge-Containers-And-Iterators) - Container semantics and iterator
  permissions
- [RazorForge Design Philosophy](RazorForge-Design-Philosophy) - Language comparisons and philosophy
- [RazorForge Concurrency Model](RazorForge-Concurrency-Model) - Multi-threaded programming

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

### `.consume()` — Ownership Transfer

**Syntax:** `entity.consume()`

```razorforge
let node = Node(42)
list.push(node.consume())  # Explicit ownership transfer
# node is now deadref
```

**Properties:**

- ✅ Transfers full ownership to receiver
- ✅ Source becomes deadref (invalid)
- ✅ Required for passing entities to containers or functions expecting ownership
- ✅ No implicit moves – always explicit

**Returns:** The entity itself (ownership transferred)

### Access Rules

1. **Inline tokens** – `.view()`/`.hijack()` must be used inline, cannot be stored
2. **Scoped tokens** – Use `viewing`/`hijacking` blocks for multiple operations
3. **Uniqueness** – `Hijacked<T>` cannot be used twice in same expression
4. **No return** – Tokens cannot be returned from routines
5. **Whole object access** – Must access the entire object, not individual fields
6. **Downgrade allowed** – Can call `.view()` within `hijacking` block
7. **No promotion** – Cannot convert temporary tokens to `Retained` or `Shared`
8. **Explicit ownership** – Use `.consume()` for ownership transfer (no implicit moves)

### Example: All Access Patterns

```razorforge
entity Counter {
    value: s32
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
list.push(counter.consume())  # counter is now deadref
```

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
routine get_value(node: Node) -> s32 {
    return node.hijack().value  # Return the VALUE, not the token
}

# ✅ ALLOWED - Use callbacks for borrowed access
routine with_node(node: Node, action: Routine<(Hijacked<Node>), Blank>) {
    action(node.hijack())
}
```

**Why this works:**

- Rust allows returning borrowed references → requires lifetime annotations (`'a`, `'b`, etc.)
- RazorForge forbids returning borrowed tokens → no lifetime annotations needed
- Same memory safety, simpler language

**What CAN be returned:**

- Owned entities (`Node`)
- Long-lived tokens (`Retained<T>`, `Tracked<T>`)
- Copied data (records, primitives)
- Containers (`List<T>`, etc.)

**What CANNOT be returned:**

- `Viewed<T>` (temporary read access)
- `Hijacked<T>` (temporary write access)

---

## Access Token Types

RazorForge provides **three categories** of single-threaded access tokens:

### Temporary Tokens (Cannot Be Returned) – Entities Only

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

### Long-Lived Tokens (Can Be Stored/Returned)

These are created by token methods and invalidate the source:

- 🟢 **`Retained<T>`** (from `retain`) – Reference counted ownership with direct access (Rc)
- 🟤 **`Tracked<Retained<T>>`** (from `track`) – Weak observer to Retained (doesn't prevent destruction)

**Properties:**

- ✅ Can be stored in fields
- ✅ Can be returned from functions
- ✅ Reference counted (for Retained), weak reference (for Tracked)
- ✅ Direct field access (for Retained)
- ⚠️ Invalidates source

**Note:** `Retained<T>` allows direct field mutation – no scoped access needed:

```razorforge
let retained = node.retain()
retained.value = 10  # Direct access, no viewing/hijacking required
```

**Tracked usage:**

```razorforge
let retained = node.retain()
let weak = retained.track()  # Tracked<Retained<Node>>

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

- ⚠️ **`Snatched<T>`** (from `.snatch()` in `danger!` blocks) – Raw reference with no safety checks, use
  `reveal_as<T>()` to access

**Properties:**

- ⚠️ No lifetime checking
- ⚠️ No borrow checking
- ⚠️ Can only be created in `danger` blocks
- ⚠️ Undefined behavior if used incorrectly

**Key Differences:**

| Aspect           | Temporary Tokens                | Long-Lived Tokens                            | Unsafe Raw              |
|------------------|---------------------------------|----------------------------------------------|-------------------------|
| **Creation**     | `.view()`/`.hijack()` on entity | `.retain()` → Retained, `.track()` → Tracked | `.snatch()` in `danger` |
| **Lifetime**     | Cannot be returned              | Can be stored/returned                       | Manual                  |
| **Checking**     | Compile-time                    | Reference counted (RC for Retained, Weak)    | None                    |
| **Invalidation** | No (temporary borrow)           | Yes (source becomes deadref)                 | N/A                     |
| **Safety**       | ✅ Always safe                   | ✅ Safe (RC/Weak)                             | ⚠️ Unsafe               |
| **Use Case**     | Temporary access to entities    | Persistent references, cycle prevention      | FFI, low-level          |

## The Invalidation Principle

**Every token creation invalidates the source:**

```razorforge
let obj = get_node()        # obj links to node

# Creating retained token invalidates obj:
let r = obj.retain()       # obj becomes deadref

# obj.value = 42            # ERROR: obj is invalidated!
```

This prevents bypassing the memory safety system – you can't have both direct access and wrapped access simultaneously.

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
let retained = node.retain()  # node invalidated
list.push(retained)            # Retained reference added
# Can still access through list
```

### Dict Key Semantics

**Dict/FixedDict/SortedDict keys must be records only** (value types with predictable equality/hashing):

```razorforge
# ✅ ALLOWED - Record as key (value type)
record UserId { id: s64 }
let dict: Dict<UserId, User> = Dict()
dict.insert(UserId(id: 42), user.consume())

# ✅ ALLOWED - Primitives as key (value type)
let dict: Dict<s32, Node> = Dict()
dict.insert(42, node.consume())

# ❌ FORBIDDEN - Entity as key (reference type with identity)
let dict: Dict<User, Data> = Dict()  # COMPILER ERROR: Entity cannot be dict key

# ❌ FORBIDDEN - Retained<T> as key
let dict: Dict<Retained<User>, Data> = Dict()  # COMPILER ERROR
```

**Why records only?**

- Records have value semantics (equality based on contents)
- Entities have identity semantics (two entities with same data are different)
- Using entity as key would break lookup when entity is modified

### Nested Container Types

```razorforge
# Owned list in dict
Dict<s32, List<Node>>  # Dict owns Lists, Lists own Nodes

# Mixed ownership
Dict<s32, Retained<List<Node>>>  # Dict owns retained lists that own nodes
```

## Core Operations

```razorforge
# Creating floating entities
public routine __create__() -> Node {
    return Node(42)  # entity exists, floating, no links
}

# Establishing first link
let mine = Node()  # 'mine' points to the floating entity

# Creating tokens (each invalidates source)
let retained = mine.retain()      # mine invalidated, retained points through RC wrapper
let weak = retained.track()       # Tracked<Retained<Node>> - weak ref to retained

# Using weak references
when weak.try_recover() {
    is None => show("Dropped"),
    else strong => {
        # strong is Retained<Node>
        strong.value = 100
    }
}

# Container operations
let list: List<Node> = List()
list.push(node)                  # node moved in, becomes deadref
let out = list.pop!()            # moved back out
```

## Wrapper Types

**Single-threaded types (5 types):**

```razorforge
# Owned (no wrapper needed)
Node  # Direct ownership when caught or in containers

# Temporary Access (entities only)
Viewed<T>              # Read-only access (from `.view()` on entity)
Hijacked<T>            # Exclusive access (from `.hijack()` on entity)

# Long-Lived Reference Counting
Retained<T>            # RC wrapped link with direct access (from `.retain()`)
Tracked<Retained<T>>   # Weak reference to Retained (from `.track()` on Retained)

# Unsafe Raw Pointer (in danger! blocks only)
Snatched<T>            # Raw pointer (from `.snatch()` - use with `reveal_as<T>()`)
```

## The Floating Entity Rule

**routines can only return floating (unwrapped) entities or retained tokens**, never temporary tokens:

```razorforge
# ✅ ALLOWED - Returns floating entity
public routine __create__() -> Node {
    return Node(42)  # entity floats out, waiting for a link
}

# ✅ ALLOWED - Returns retained tokens
public routine __create__() -> Retained<Node> {
    return Node(42).retain()  # Regular routines CAN return retained tokens
}

# ❌ FORBIDDEN - Cannot return temporary tokens
routine get_view(node: Node) -> Viewed<Node> {
    return node.view()  # COMPILER ERROR: Cannot return Viewed<T>
}

# ✅ CORRECT - Return the value, not the token
routine get_value(node: Node) -> s32 {
    return node.hijack().value  # Return the VALUE, not the token
}
```

## Memory Operation Matrix

| From ↓ To →                 | transferred | retain 🟢      | track 🟤                 | snatch! ⚠️ (danger!) |
|-----------------------------|-------------|----------------|--------------------------|----------------------|
| **Entity (floating)**       | ✅ Container | ✅              | ❌                        | ❌                    |
| **Retained 🟢**             | ❌           | ✅ Inc RC       | ✅ → Tracked<Retained<T>> | ✅ → Snatched<T>      |
| **Tracked<Retained<T>> 🟤** | ❌           | ✅ Via recover! | ✅ Clone weak             | ❌                    |
| **Snatched<T> ⚠️**          | ⚠️ Unsafe   | ⚠️ reveal_as   | ❌                        | N/A                  |

**Key points:**

* `track()` on `Retained<T>` produces `Tracked<Retained<T>>` (explicit wrapping)
* `try_recover()` on `Tracked<Retained<T>>` returns `Maybe<Retained<T>>`
* Weak references wrap the strong reference type, not the inner data

**Note on Temporary Tokens:** `Viewed<T>` and `Hijacked<T>` are temporary tokens (created via
`.view()`/`.hijack()` methods on entities). They cannot be returned from routines and thus don't appear in
this matrix. They exist only within the current scope and cannot be converted to other token types.

**Temporary Token Creation:**

| Source           | `.view()` produces | `.hijack()` produces |
|------------------|--------------------|----------------------|
| **Owned entity** | `Viewed<T>`        | `Hijacked<T>`        |

**Note**: All transitions (except incrementing RC on Retained or cloning Tracked) invalidate the source.

## Common Patterns

### Building Reference-Counted Data Structures

```razorforge
entity Node {
    value: s32,
    next: Retained<Node>?,
    prev: Tracked<Retained<Node>>?  # Weak to prevent cycles
}

routine link_two_nodes(n1: Retained<Node>, n2: Retained<Node>) {
    n1.next = n2
    n2.prev = n1.track()  # Tracked<Retained<Node>> - weak back-reference
}
```

### Working with Containers

```razorforge
# Owned container - moves values
routine process_list() -> List<Node> {
    let list: List<Node> = List()

    let n1 = Node(1)
    list.push(n1)  # n1 moved in, becomes deadref

    let n2 = Node(2)
    list.push(n2)  # n2 moved in, becomes deadref

    return list  # Return whole list
}

# Reference-counted container - for multiple access
routine retained_cache() -> Dict<ValueText<letter32, 64>, Retained<Document>> {
    let cache = Dict()

    let key: ValueText<letter32, 64> = "report"
    let doc = Document()

    cache.insert(key, doc.retain())  # Both retained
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

## Container Element Access

Elements in containers are accessed through the container's access methods. For detailed information on container
semantics, element access, and iterator permissions,
see [RazorForge Containers And Iterators](RazorForge-Containers-And-Iterators).

**Quick reference:**

```razorforge
let list: List<Node> = [Node(1).consume(), Node(2).consume(), Node(3).consume()]

# Option 1: Remove from container first
let elem = list.pop()
elem.hijack().value = 42  # Inline access

# Option 2: Access the entire container with scoped syntax
hijacking list as h {
    h[0].value = 42  # Modify through container
}

# Read access (inline)
show(list.view()[0].value)
```

## Compiler Analysis

The compiler automatically infers method behavior to enable safe and ergonomic memory access without manual annotations.
For detailed information on how the compiler analyzes code,
see [RazorForge Compiler Analysis](RazorForge-Compiler-Analysis).

**Key inference systems:**

- **Method Mutation Inference** - Determines which methods mutate `me`
- **Structural Modification Inference** - Determines which methods modify container structure

Both systems work automatically at compile time, requiring **no manual annotations** from the programmer.

The compiler automatically infers which methods mutate `me` by analyzing field writes and call graphs. This allows
methods to work seamlessly with both `Viewed<T>` (read-only) and `Hijacked<T>` (mutable) tokens without requiring
separate APIs or manual annotations.

**Example:**

```razorforge
entity Counter {
    private var value: s32
}

# Compiler infers: NOT mutating (only reads me.value)
routine Counter.get_value() -> s32 {
    return me.value
}

# Compiler infers: mutating (writes to me.value)
routine Counter.increment() {
    me.value += 1
}
```

Tokens automatically enforce these inferences - `Viewed<Counter>` can only call `get_value()`, while `Hijacked<Counter>`
can call both methods.

For complete details,
see [RazorForge Compiler Analysis - Method Mutation Inference](RazorForge-Compiler-Analysis#method-mutation-inference).

## Containers and Iteration

For detailed information on containers and iterators,
see [RazorForge Containers And Iterators](RazorForge-Containers-And-Iterators).

RazorForge uses a three-level permission model for iterators:

- **R (Read-only)**: Yields `Viewed<T>`, can only read elements
- **RW (Read-write)**: Yields `Hijacked<T>`, can mutate elements in-place (buffer stays fixed)
- **RWM (Read-write-migratable)**: Yields owned `T`, can consume and relocate buffers

**Quick example:**

```razorforge
# R - Read-only iteration (yields Viewed<T>)
viewing list as v {
    for item in v {
        show(item.value)  # ✅ Read-only access
    }
    # item.increment()  # ❌ Compile error - R permission only
}

# RW - Read-write iteration (yields Hijacked<T>, structure locked)
hijacking list as h {
    for item in h {
        item.increment()  # ✅ Can mutate element fields
    }
    # h.push(x)     # ❌ BANNED - structure modification
    # h.pop()       # ❌ BANNED - structure modification
    # h.remove(x)   # ❌ BANNED - structure modification
}
# Structure modification allowed outside iteration
hijacking list as h {
    h.push(x)   # ✅ OK outside iteration
}

# RW for Retained (supports scoped syntax)
let retained = list.retain()
hijacking retained as h {
    for item in h {
        item.increment()  # ✅ Can mutate elements
    }
    # h.push(x)  # ❌ BANNED during iteration
    h.push(x)   # ✅ OK outside iteration (RWM permission)
}

# RWM - Consuming iteration (yields owned T)
for item in list.consume() {
    transfer(item)  # ✅ item is owned T, full ownership
}
# list is now deadref - all elements consumed
```

**Migratable operations are banned during iteration for all tokens.** Migratable operations (push, pop, remove, etc.)
can relocate the buffer, invalidating iterators. The compiler automatically infers which methods are migratable by
analyzing `DynamicSlice` modifications.

For complete details on iterator permissions, migratable inference, and container patterns, see:

- [RazorForge Containers And Iterators](RazorForge-Containers-And-Iterators) - Full iterator and container documentation
- [RazorForge Compiler Analysis](RazorForge-Compiler-Analysis#migratable-modification-inference) - How migratable
  inference works

## No Partial Access

Entities maintain validity as a whole – you cannot view/hijack individual fields:

```razorforge
entity Person {
    var first_name: Text<letter32>
    var last_name: Text<letter32>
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
- **Theatrical operations** - Every memory operation is visible (`.view()`, `.hijack()`, `.retain()`)

## Summary

RazorForge's single-threaded memory model provides:

✅ **Complete** — 5 types covering all access patterns:

- **Temporary access**: `Viewed<T>`, `Hijacked<T>` (via `.view()`/`.hijack()` methods, cannot be returned)
- **Long-lived**: `Retained<T>` (direct access), `Tracked<Retained<T>>` (weak refs)
- **Unsafe**: `Snatched<T>` (raw pointer from `.snatch!()` in `danger!`)

✅ **Explicit** — Every memory operation is visible (`.view()`, `.hijack()`, `.consume()`, `.retain()`)
✅ **No lifetimes** — Tokens cannot be returned, eliminating lifetime annotations entirely
✅ **Automatic cleanup** — Tokens go out of scope, source becomes usable again
✅ **Clear semantics** — Invalidation principle prevents confusion
✅ **Direct access for Retained** — No view/hijack needed for `Retained<T>`
✅ **Escape hatch** — Raw pointers available when needed

**The Heist Theme**: Memory management as a coordinated heist — view the target, hijack control, retain your share,
track the loot, or just snatch it raw!

**For multi-threaded programming** with `Shared<T, Policy>`, `Tracked<Shared<T, Policy>>`, `inspecting`/`seizing`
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
- **[Collections](Collections)** - Container types with memory model
