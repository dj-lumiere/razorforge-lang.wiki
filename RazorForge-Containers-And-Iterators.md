# RazorForge Containers and Iterators

## Overview

This document covers **container semantics** and **iterator permissions** in RazorForge's single-threaded memory model.

**Key concepts:**

1. **Container ownership** - Containers own their contents by default
2. **Element access** - How to access and modify container elements
3. **Iterator permissions** - R/RW/RWM permission model
4. **Migratable operations** - What operations can relocate container buffers

**Related documentation:**

- [RazorForge Memory Model](RazorForge-Memory-Model) - Core memory management and token types
- [RazorForge Compiler Analysis](RazorForge-Compiler-Analysis) - How migratable modification is inferred
- [RazorForge Concurrency Model](RazorForge-Concurrency-Model) - Multi-threaded iterators
- [Collections](Collections) - Specific container types and their APIs

---

## Table of Contents

- [Container Semantics](#container-semantics)
    - [Containers Own Their Contents By Default](#containers-own-their-contents-by-default)
    - [No Lifetime Issues](#no-lifetime-issues)
    - [Explicit Reference Counting When Needed](#explicit-reference-counting-when-needed)
    - [Dict Key Semantics](#dict-key-semantics)
    - [Nested Container Types](#nested-container-types)
- [Container Element Access](#container-element-access)
- [Iterator Permissions (Single-threaded)](#iterator-permissions-single-threaded)
    - [The Three Permission Levels: R/RW/RWM](#the-three-permission-levels-rrwrwm)
    - [Single-threaded Token → Permission Mapping](#single-threaded-token--permission-mapping)
    - [Single-threaded Permission Table](#single-threaded-permission-table)
    - [Migratable Operation Rules](#migratable-operation-rules)
    - [Iterator Summary](#iterator-summary)
- [Common Patterns](#common-patterns)

---

## Container Semantics

### Containers Own Their Contents By Default

**Containers move values in and out:**

```razorforge
# Default: containers OWN their contents
let list: List<Node> = List()
let node = Node(42)
list.add_last(steal node)    # node moved into list, becomes deadref
# node.value = 10            # ERROR: node is dead

let retrieved = list.remove_last!()  # Moves back out, you own it again
retrieved.value = 10        # OK: now valid
```

### No Lifetime Issues

Since moved entities become deadrefs, there are no lifetime problems:

- Original reference is invalidated
- Container fully owns the entity
- Can only retrieve by moving out (`add_*`, `remove_*`, etc.)

### Explicit Reference Counting When Needed

```razorforge
# For reference-counted access, use Shared<T> explicitly
let list: List<Shared<Node>> = List()
let node = Node(42)
let shared = node.share()  # node invalidated
list.add_last(shared)      # Shared reference added
# Can still access through list
```

### Dict Key Semantics

**Dict/FixedDict/SortedDict keys must be records only** (value types with predictable equality/hashing):

```razorforge
# ✅ ALLOWED - Record as key (value type)
record UserId {
    id: S64
`}
let dict: Dict<UserId, User> = Dict()
dict.insert(UserId(id: 42), steal user)

# ✅ ALLOWED - Primitives as key (value type)
let dict: Dict<S32, Node> = Dict()
dict.insert(42, steal node)

# ❌ FORBIDDEN - Entity as key (reference type with identity)
let dict: Dict<User, Data> = Dict()  # COMPILER ERROR: Entity cannot be dict key

# ❌ FORBIDDEN - Shared<T> as key
let dict: Dict<Shared<User>, Data> = Dict()  # COMPILER ERROR
```

**Why records only?**

- Records have value semantics (equality based on contents)
- Entities have identity semantics (two entities with same data are different)
- Using entity as key would break lookup when entity is modified

### Nested Container Types

```razorforge
# Owned list in dict
Dict<S32, List<Node>>  # Dict owns Lists, Lists own Nodes

# Mixed ownership
Dict<S32, Shared<List<Node>>>  # Dict owns shared lists that own nodes
```

---

## Container Element Access

Elements in containers are accessed through the container's access methods:

```razorforge
let list: List<Node> = [steal Node(1), steal Node(2), steal Node(3)]

# Option 1: Remove from container first
let elem = list.remove_first!()
elem.hijack().value = 42  # Inline access

# Option 2: Access the entire container with scoped syntax
hijacking list as h {
    h[0].value = 42  # Modify through container
}

# Read access (inline)
show(list.view()[0].value)
```

---

## Iterator Permissions (Single-threaded)

### The Three Permission Levels: R/RW/RWM

Iterators have three permission levels:

| Permission | Meaning                                     | Can Read | Can Mutate Elements | Can Relocate Buffers |
|------------|---------------------------------------------|----------|---------------------|----------------------|
| **R**      | Read-only                                   | ✅        | ❌                   | ❌                    |
| **RW**     | Read-write (buffer locked during iteration) | ✅        | ✅                   | ❌                    |
| **RWM**    | Read-write-migratable (consuming/draining)  | ✅        | ✅                   | ✅                    |

### Single-threaded Token → Permission Mapping

```razorforge
# R - Read-only iteration (yields Viewed<T>)
viewing list as v {
    for item in v {
        show(item.value)  # ✅ Read-only access
    }
    # item.increment()  # ❌ Compile error - R permission only
}

# RW - Read-write iteration (yields Hijacked<T>, buffer locked during iteration)
hijacking list as h {
    for item in h {
        item.increment()  # ✅ Can mutate element fields
    }
    # h.add_last(x)     # ❌ BANNED during iteration - migratable ops would relocate buffer
    # h.remove_last!()  # ❌ BANNED during iteration - migratable ops would relocate buffer
    # h.remove!(at: x)  # ❌ BANNED during iteration - migratable ops would relocate buffer
}

# Migratable operations allowed OUTSIDE iteration on exclusive tokens
hijacking list as h {
    h.add_last(x)     # ✅ OK - not iterating, exclusive access (RWM permission)
    h.remove_last!()
    h.remove!(at: 1)
}

# RW for Shared (direct access)
let shared = list.share()
for item in shared {
    item.increment()  # ✅ Can mutate elements
}
# shared.add_last(x)  # ❌ BANNED during iteration - structure is locked

# Migratable operations on Shared allowed outside iteration
shared.add_last(x)     # ✅ OK - direct access on Shared<List<T>>
shared.remove_last!()
shared.remove!(at: 0)

# RWM - Consuming iteration (yields owned T)
for item in steal list {
    transfer(steal item)  # ✅ item is owned T, full ownership
}
# list is now deadref - all elements consumed
```

### Single-threaded Permission Table

| Token Type           | Permission                           | Yields        | Buffer Relocation                        |
|----------------------|--------------------------------------|---------------|------------------------------------------|
| `Viewed<List<T>>`    | R                                    | `Viewed<T>`   | ❌ Never                                  |
| `Hijacked<List<T>>`  | RW (iterating) / RWM (not iterating) | `Hijacked<T>` | ❌ During iteration / ✅ Outside iteration |
| `steal List<T>`      | RWM                                  | `T` (owned)   | ✅ Consuming - empties list               |

**Note:** `Shared<T>` allows direct access (no scoped syntax needed):

```razorforge
let shared = list.share()

# Direct field access
shared.count  # ✅ Direct access to fields

# Direct iteration
for item in shared {
    show(item)         # ✅ Read access
    item.increment()   # ✅ Mutate elements
}
```

### Migratable Operation Rules

**Rule:** Migratable operations are **banned during iteration** for all tokens (Viewed, Hijacked). Outside iteration,
exclusive tokens (Hijacked) have RWM permission and can perform migratable operations.

**Migratable methods** are those that can relocate container buffers (add_last, remove_first, remove, resize, etc.). The compiler
automatically infers which methods are migratable by analyzing whether they can trigger heap buffer
relocation.

For details on how migratable inference works,
see [RazorForge Compiler Analysis - Migratable Modification Inference](RazorForge-Compiler-Analysis#migratable-modification-inference).

**Enforcement:**

```razorforge
# ✅ ALLOWED - Exclusive tokens can call migratable methods OUTSIDE iteration
hijacking list as h {
    h.add_last(new_item)   # ✅ OK - not iterating, exclusive access (RWM permission)
    h.remove_last!()      # ✅ OK - not iterating, exclusive access
    h.remove!(at: 1)        # ✅ OK - not iterating, exclusive access
    h[0] = new_value   # ✅ OK - write operation

    # ❌ BANNED - Migratable methods during iteration
    for item in h {
        item.mutate()     # ✅ OK - element mutation
        h[0] = new_value  # ✅ OK - write operation
        # h.add_last(x)   # ❌ BANNED - would relocate buffer, invalidating iterator
    }

    h.add_last(another)    # ✅ OK again - iteration finished (RWM permission)
}

# ❌ BANNED - Read-only tokens never allow migratable operations
viewing list as v {
    # v.add_last(x)  # ❌ Compile error - read-only token
    show(v[0])  # ✅ OK - read-only access
}

# ✅ ALLOWED - Owned containers always allow migratable operations
list.add_last(new_item)
list.remove_last!()
list.remove(at: 0)

# ✅ ALLOWED - Consuming iteration (RWM permission)
var kept: List<Node> = List()
for item in steal list {
    if condition(item) {
        kept.add_last(steal item)  # Keep this one
    }
    # Otherwise item is dropped
}
```

**Why this design:**

1. **Iterator invalidation prevention** - During iteration, relocating the buffer would invalidate the iterator's
   pointer, causing undefined behavior.
2. **Permission model clarity** - The R/RW/RWM model maps to iteration state:
    - **R** = Read-only (Viewed tokens)
    - **RW** = Read + Write in-place (Hijacked during iteration, buffer locked)
    - **RWM** = Read + Write + Migratable (Hijacked outside iteration, or owned containers)
3. **Consistency** - Same rules for single-threaded (Hijacked) and multi-threaded (Seized).
4. **Direct field access works** - Inside entity methods, direct field access doesn't create tokens:
    ```razorforge
    entity MyEntity {
       var items: List<T>
    }
    
    routine MyEntity.add_item(item: T) {
        me.items.add_last(item)  # ✅ Direct field access, not a token, always RWM
    }
    ```

### Iterator Summary

Single-threaded iterator system:

- ✅ **R/RW/RWM permissions** - clear what each iterator can do based on token type and iteration state
- ✅ **Automatic token propagation** - iterator yields match container token
- ✅ **Migratable inference** - compiler detects buffer relocation operations automatically
- ✅ **Buffer lock during iteration** - prevents iterator invalidation from buffer relocation
- ✅ **Explicit consuming iteration** - via `steal` keyword
- ✅ **Compile-time safe** - violations caught at compile time

For multi-threaded iteration (`Inspected<T>`, `Seized<T>`),
see [RazorForge Concurrency Model](RazorForge-Concurrency-Model).

---

## Common Patterns

### Building Collections

```razorforge
# Option 1: Build and populate
let list: List<Node> = List()
list.add_last(steal Node(1))
list.add_last(steal Node(2))
list.add_last(steal Node(3))

# Option 2: Use array literal with steal
let list: List<Node> = [
    steal Node(1),
    steal Node(2),
    steal Node(3)
]
```

### Filter Pattern

```razorforge
# Filter using consuming iteration
let original: List<Node> = build_list()
var filtered: List<Node> = List()

for item in steal original {
    if item.value > 10 {
        filtered.add_last(steal item)  # Transfer ownership
    }
    # Otherwise item is dropped
}
# original is now deadref
```

### Transform Pattern

```razorforge
# Transform elements using consuming iteration
let nodes: List<Node> = build_list()
var transformed: List<ProcessedNode> = List()

for node in steal nodes {
    let processed = ProcessedNode(data: node.value * 2)
    transformed.add_last(steal processed)
}
```

### Read-Only Iteration

```razorforge
let list: List<Counter> = build_list()

# Read without borrowing
viewing list as v {
    for counter in v {
        show(counter.get_value())  # Read-only access
    }
}
# list still usable here
```

### Mutating Iteration

```razorforge
let list: List<Counter> = build_list()

# Mutate elements in place
hijacking list as h {
    for counter in h {
        counter.increment()  # Mutable access to elements
    }
}
# list still usable here
```

### Working with Reference-Counted Elements

```razorforge
# Create list of shared elements
let list: List<Shared<Node>> = List()
let node = Node(42)
list.add_last(node.share())  # node invalidated

# Access through shared references
hijacking list as h {
    h[0].value = 100  # Direct access through Shared
}

# Shared elements can be cloned
let copy = list.view()[0]  # Clones the Shared reference
```

---

## Summary

RazorForge's container and iterator model provides:

✅ **Clear ownership** - Containers own contents by default, explicit `steal` for transfers
✅ **Type-safe keys** - Only records can be dict keys (value semantics)
✅ **Permission levels** - R/RW/RWM clearly define what each iterator can do
✅ **Migratable safety** - Buffer relocation banned during iteration (automatic inference)
✅ **Predictable iteration** - Buffer is locked during iteration to prevent invalidation
✅ **Flexible access** - Direct ownership, reference counting, or borrowing as needed
✅ **Compile-time enforcement** - All violations caught before runtime

**The Mental Model:** Containers are vaults that own their contents. You can borrow to peek inside (R), borrow to modify
contents in-place (RW), or transfer everything out with full relocation rights (RWM). The buffer is locked while you're
iterating to prevent accidents.
