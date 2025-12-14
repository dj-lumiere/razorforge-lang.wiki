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
- [Temporary Access: view and hijack](#temporary-access-view-and-hijack)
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
- [Method Mutation Inference](#method-mutation-inference)
- [Iteration and Iterator Permissions (Single-threaded)](#iteration-and-iterator-permissions-single-threaded)
- [No Partial Access](#no-partial-access)
- [Inline Equivalency](#inline-equivalency)
- [Philosophy: Why This Works](#philosophy-why-this-works)
- [Ownership Model: RazorForge vs Rust/C++](#ownership-model-razorforge-vs-rustc)
- [Comparison with Other Languages](#comparison-with-other-languages)
- [Summary](#summary)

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

**Note:** Global residents use **direct access** instead – no tokens needed.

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

# Temporary Access (entities/residents only)
Viewed<T>              # Read-only access (from `.view()` on entity/resident)
Hijacked<T>            # Exclusive access (from `.hijack()` on entity/resident)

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
`.view()`/`.hijack()` methods on entities/residents). They cannot be returned from routines and thus don't appear in
this matrix. They exist only within the current scope and cannot be converted to other token types.

**Temporary Token Creation:**

| Source                    | `.view()` produces | `.hijack()` produces |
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

Elements in containers are accessed through the container's access methods:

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

## Method Mutation Inference

### The Problem: API Duplication and Unclear Mutation

Without compile-time knowledge of which methods mutate `me`, the language would face two problems:

**Problem 1: API Duplication**

```razorforge
# ❌ WITHOUT INFERENCE - Need separate methods for viewed/hijacked
entity List<T> {
    private var _buffer: pointer
    private var _count: uaddr
}

routine List<T>.get(index: uaddr) -> Viewed<T> {
    # Read-only version for Viewed<List<T>>
    return me._buffer[index].view()
}

routine List<T>.get_mut(index: uaddr) -> Hijacked<T> {
    # Mutable version for Hijacked<List<T>>
    return me._buffer[index].hijack()
}
```

**Problem 2: Unclear Self-Modifying Behavior**

```razorforge
# Without annotations, unclear which methods mutate
routine Counter.increment() { ... }  # Does this mutate me?
routine Counter.get_value() { ... }  # What about this?
```

### The Solution: Automatic Mutation Inference

RazorForge's compiler **automatically infers** which methods mutate `me` by analyzing:

1. **Direct field writes** - `me.field = value` marks method as mutating
2. **Call graph analysis** - Calling a mutating method marks caller as mutating
3. **Transitive propagation** - Mutation flows through the entire call chain

**No manual annotations needed** - the compiler determines this automatically at compile time.

### How It Works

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

# Compiler infers: mutating (calls increment which mutates)
routine Counter.add(amount: s32) {
    for i in 0 to amount - 1 {
        me.increment()  # Calls mutating method
    }
}
```

### Usage with Tokens

Once the compiler knows which methods mutate, tokens work seamlessly:

```razorforge
let counter = Counter(value: 0)

# ✅ Read-only token can call non-mutating methods
viewing counter as v {
    show(v.get_value())  # OK - get_value() doesn't mutate
}

# ❌ Read-only token cannot call mutating methods
viewing counter as v {
    v.increment()  # Compile error: increment() mutates, but v is Viewed<Counter>
}

# ✅ Mutable token can call any method
hijacking counter as h {
    show(h.get_value())  # OK - non-mutating
    h.increment()        # OK - mutating
    h.add(amount: 5)     # OK - mutating
}
```

### Container Access with Inferred Mutation

The real power shows with container element access:

```razorforge
entity List<T> {
    private var _buffer: pointer
    private var _count: uaddr
}

# Single method adapts to caller's token type
routine List<T>.get!(index: uaddr) -> T {
    if index >= me._count {
        throw IndexOutOfBounds()
    }
    # Compiler infers: NOT mutating (only reads)
    return me._buffer[index]
}

# Usage automatically adapts
let list: List<Counter> = build_list()

# Viewed<List<Counter>> → returns Viewed<Counter>
let view_elem = list.view().get!(index: 0)  # view_elem is Viewed<Counter>
show(view_elem.get_value())  # ✅ Can call non-mutating methods

# Hijacked<List<Counter>> → returns Hijacked<Counter>
let hijack_elem = list.hijack().get!(index: 0)  # hijack_elem is Hijacked<Counter>
hijack_elem.increment()  # ✅ Can call mutating methods
```

### No Const Correctness Problem

Unlike C++ const correctness, RazorForge's mutation inference is **not viral**:

```razorforge
# ❌ C++ style would require const annotations everywhere
# routine Counter.get_value() const -> s32 { ... }
# routine show(const Counter& c) { ... }
# routine process(const List<Counter>& list) { ... }
# # Const annotations spread through entire call chain!

# ✅ RazorForge - no annotations needed
routine Counter.get_value() -> s32 {
    return me.value  # Compiler infers: not mutating
}

routine show_counter(c: Viewed<Counter>) {
    show(c.get_value())  # Just works - compiler knows get_value() is safe
}

routine process(list: Viewed<List<Counter>>) {
    for i in 0 to list.count - 1 {
        show_counter(list.get!(index: i))  # Automatic token propagation
    }
}
```

### Benefits

**1. Single API** - No need for separate `get`/`get_mut` methods. 
**2. Clear semantics** - Compiler enforces which methods work with which tokens. 
**3. No viral annotations** - Methods don't need `mutates` or `const` keywords. 
**4. Compile-time safe** - Errors caught at call site, not runtime. 
**5. Performance** - Analysis is ~5-10% compile time, comparable to type inference. 
**6. Natural code** - Write methods normally, compiler figures out mutation. 

### Implementation Details

The compiler performs **three-phase analysis**:

**Phase 1: Direct Analysis**

```
For each method:
    If writes to any field of me → mark as mutating
    If calls .hijack() on me fields → mark as mutating
```

**Phase 2: Call Graph Propagation**

```
Build call graph
For each method that calls a mutating method:
    Mark as mutating
Repeat until fixpoint (no changes)
```

**Phase 3: Token Checking**

```
At each method call on a token:
    If token is Viewed<T> or Inspected<T>:
        If method mutates → compile error
    If token is Hijacked<T> or Seized<T>:
        Allow any method
```

### Summary

Mutation inference eliminates the const correctness problem while maintaining compile-time safety:

- ✅ **No API duplication** - single method adapts to token type
- ✅ **Clear mutation semantics** - compiler knows which methods mutate
- ✅ **No viral annotations** - no need to mark methods as const/mutating
- ✅ **Automatic token propagation** - return types adapt based on receiver
- ✅ **Compile-time safe** - mutation violations caught at compile time
- ✅ **Performance** - ~5-10% compile time overhead (acceptable cost)

## Iteration and Iterator Permissions (Single-threaded)

### The Three Permission Levels: R/RW/RWS

Iterators have three permission levels:

| Permission | Meaning                                   | Can Read | Can Mutate Elements | Can Modify Structure |
|------------|-------------------------------------------|----------|---------------------|----------------------|
| **R**      | Read-only                                 | ✅        | ❌                   | ❌                    |
| **RW**     | Read-write (structure locked)             | ✅        | ✅                   | ❌                    |
| **RWS**    | Read-write-structure (consuming/draining) | ✅        | ✅                   | ✅                    |

### Single-threaded Token → Permission Mapping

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
    h.push(x)   # ✅ OK outside iteration
}

# RWS - Consuming iteration (yields owned T)
for item in list.consume() {
    transfer(item)  # ✅ item is owned T, full ownership
}
# list is now deadref - all elements consumed
```

### Single-threaded Permission Table

| Token Type           | Permission | Yields        | Structure Modification       |
|----------------------|------------|---------------|------------------------------|
| `Viewed<List<T>>`    | R          | `Viewed<T>`   | ❌ Never                      |
| `Hijacked<List<T>>`  | RW         | `Hijacked<T>` | ❌ Never (tokens are borrows) |
| `List<T>` (.consume) | RWS        | `T` (owned)   | ✅ Consuming - empties list   |

**Note:** `Retained<T>` supports the same access patterns as owned entities:

```razorforge
let retained = list.retain()

# Direct field access (no tokens needed)
retained.count  # ✅ Direct access to fields

# Scoped iteration
hijacking retained as h {
    for item in h { ... }  # ✅ h is Hijacked<List<T>>
}

viewing retained as v {
    for item in v { ... }  # ✅ v is Viewed<List<T>>
}
```

### Structure Modification and Structural Inference

**Rule:** Structure modification is **banned for all tokens** (Viewed, Hijacked). Only owned containers can modify
structure.

**Automatic Structural Inference**

The compiler automatically infers which methods perform structural modifications by analyzing whether they modify
`DynamicSlice` control structures. No manual annotations needed.

**Base case:** A method is structural if it modifies the `DynamicSlice` metadata (pointer, size, capacity) rather than
just writing data within the existing allocation.

```razorforge
entity List<T> {
    private var _buffer: DynamicSlice  # The key: heap allocation control structure
    private var _count: uaddr
}

# Compiler infers: STRUCTURAL (modifies _buffer control structure)
routine List<T>.push(value: T) {
    # Potentially resizes _buffer, changes _count
    # Modifies DynamicSlice metadata → structural
}

# Compiler infers: STRUCTURAL (modifies _buffer control structure)
routine List<T>.pop!() -> T {
    # Removes element, changes _count, potentially shrinks _buffer
    # Modifies DynamicSlice metadata → structural
}

# Compiler infers: STRUCTURAL (modifies _buffer control structure)
routine List<T>.remove(index: uaddr) -> T {
    # Removes element, shifts data, changes structure
    # Modifies DynamicSlice metadata → structural
}

# Compiler infers: NON-STRUCTURAL (only writes data)
routine List<T>.__getitem__(index: uaddr) -> T {
    # Called via list[index] - reads element only
    danger! {
        return me._buffer.read_as<T>(offset: index)
    }
    # Only reads from existing allocation → non-structural
}

# Compiler infers: NON-STRUCTURAL (only writes data)
routine List<T>.__setitem__(index: uaddr, value: T) {
    # Called via list[index] = value - mutates element in-place
    danger! {
        me._buffer.write_as<T>(offset: index, value: value)
    }
    # Only writes to existing allocation → non-structural
}
```

**Inference Process:**

The compiler performs structural analysis similar to mutation inference:

1. **Direct analysis** - Does the method modify `DynamicSlice` fields (`_buffer`, size, capacity)?
2. **Call graph analysis** - Does the method call structural methods on `me`?
3. **Transitive propagation** - Structural property flows through the call chain

**Important:** Conditional branches don't matter - if *any* code path performs structural modifications, the entire
method is structural. This ensures safety across all possible execution paths.

```razorforge
routine List<T>.maybe_push(value: T, condition: bool) {
    if condition {
        me.push(value)  # Structural operation in conditional branch
    }
    # Entire method is structural - cannot be called on tokens
}
```

**Enforcement:**

```razorforge
# ❌ BANNED - Tokens cannot call structural methods
hijacking list as h {
    h.push(new_item)   # ❌ Compile error - structural operation not allowed on tokens
    h.pop()            # ❌ Compile error - structural operation not allowed on tokens
    h.remove(0)        # ❌ Compile error - structural operation not allowed on tokens
    h[0] = new_value   # ✅ OK - __setitem__ inferred as non-structural
}

viewing list as v {
    # v.push(x)  # ❌ Compile error - structural operation not allowed on tokens
    show(v[0])  # ✅ OK - read-only access
}

# ✅ ALLOWED - Use owned container for structural modification
list.push(new_item)
list.pop()
list.remove(0)

# ✅ ALLOWED - Use consuming iteration (RWS)
var kept: List<Node> = List()
for item in list.consume() {
    if condition(item) {
        kept.push(item)  # Keep this one
    }
    # Otherwise item is dropped
}
```

**Why this design:**

1. **Memory management base case** - Structural operations modify `DynamicSlice` control structures (allocation/
   deallocation), which is the fundamental memory management operation.
2. **Automatic inference** - Like mutation inference, structural detection is automatic. No manual annotations needed.
3. **Ownership semantics** - `push(item)` transfers ownership of item into container. This is an ownership operation,
   not just mutation.
4. **Tokens are borrows** - Viewed/Hijacked are temporary borrows for accessing elements, not for transferring
   ownership or managing allocations.
5. **Consistency** - Same rules for single-threaded (Hijacked) and multi-threaded (Seized).
6. **Direct field access works** - Inside entity methods, direct field access doesn't create tokens:
   ```razorforge
   entity MyEntity {
       var items: List<T>
   }

   routine MyEntity.add_item(item: T) {
       me.items.push(item)  # ✅ Direct field access, not a token
   }
   ```

### Iterator Summary

Single-threaded iterator system:

- ✅ **R/RW/RWS permissions** - clear what each iterator can do
- ✅ **Automatic token propagation** - iterator yields match container token
- ✅ **Structural inference** - compiler detects DynamicSlice modifications automatically
- ✅ **Structure lock during iteration** - prevents iterator invalidation
- ✅ **Explicit consuming iteration** - via `.consume()` method
- ✅ **Compile-time safe** - violations caught at compile time

For multi-threaded iteration (`Inspected<T>`, `Seized<T>`),
see [RazorForge Concurrency Model](RazorForge-Concurrency-Model.md).

## No Partial Access

Entities and residents maintain validity as a whole – you cannot view/hijack individual fields:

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

## Philosophy: Why This Works

### No Lifetime Annotations Needed

By forbidding reference returns from routines, we eliminate the entire category of lifetime problems:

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

- **steal!** — Taking back what's yours
- **retain** — Keeping your reference
- **track** — Following from a distance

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
record Point {
    var x: f32
    var y: f32
}
let p1 = Point(x: 1.0, y: 2.0)
let p2 = p1  # Always copies

# Reference type (fixed size) - handle-based
resident Logger {
    var count: s32
}
global var logger = Logger(count: 0)
# Must use scoped access or tokens

# Reference type (dynamic size) - handle-based
entity Node {
    var value: s32
}
let node = Node(value: 42)
let retained = node.retain()  # Explicit token creation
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
let retained = node.retain()  # Copies handle into Retained<T> wrapper, invalidates node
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
let node2 = Node(value: 2, next: node1.retain())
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
| **Ownership Transfer**   | `.consume()` explicit                | Move (implicit)                 | Move (often implicit) | Value/Reference types |
| **Source Invalidation**  | Always explicit (deadref)            | Sometimes implicit (moved-from) | Never                 | Never                 |
| **Container Semantics**  | Handle transfer + invalidation       | Move by default                 | Copy/Move varies      | Copy/Reference        |
| **Mutable Borrow**       | `.hijack()` → `Hijacked<T>`          | `&mut T`                        | `T&` or `T*`          | `inout`               |
| **Immutable Borrow**     | `.view()` → `Viewed<T>`              | `&T`                            | `const T&`            | `let` binding         |
| **Reference Counting**   | `.retain()` → `Retained<T>`          | `Rc<RefCell<T>>`                | `shared_ptr`          | `class` (ARC)         |
| **Weak References**      | `.track()` → `Tracked<T>`            | `Weak<T>`                       | `weak_ptr`            | `weak`                |
| **Lifetime Annotations** | ❌ Not needed!                        | ✅ Required                      | ❌ None                | ❌ None                |
| **Memory Safety**        | Compile-time + runtime               | Compile-time                    | Manual                | Runtime (ARC)         |
| **Memory Spaces**        | Named (temporary/dynamic/persistent) | Generic (stack/heap)            | Generic (stack/heap)  | Generic (stack/heap)  |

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
