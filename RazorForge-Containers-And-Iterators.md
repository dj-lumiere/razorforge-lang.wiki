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

---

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
    # h.push(x)     # ❌ BANNED during iteration - migratable ops would relocate buffer
    # h.pop()       # ❌ BANNED during iteration - migratable ops would relocate buffer
    # h.remove(x)   # ❌ BANNED during iteration - migratable ops would relocate buffer
}

# Migratable operations allowed OUTSIDE iteration on exclusive tokens
hijacking list as h {
    h.push(x)   # ✅ OK - not iterating, exclusive access (RWM permission)
    h.pop()
    h.remove(0)
}

# RW for Retained (supports scoped syntax)
let retained = list.retain()
hijacking retained as h {
    for item in h {
        item.increment()  # ✅ Can mutate elements
    }
    # h.push(x)  # ❌ BANNED during iteration
}

# Migratable operations on Retained via direct access or outside iteration
retained.push(x)   # ✅ OK - direct field access on Retained<List<T>>
retained.pop()
retained.remove(0)

# RWM - Consuming iteration (yields owned T)
for item in list.consume() {
    transfer(item)  # ✅ item is owned T, full ownership
}
# list is now deadref - all elements consumed
```

### Single-threaded Permission Table

| Token Type           | Permission                           | Yields        | Buffer Relocation                        |
|----------------------|--------------------------------------|---------------|------------------------------------------|
| `Viewed<List<T>>`    | R                                    | `Viewed<T>`   | ❌ Never                                  |
| `Hijacked<List<T>>`  | RW (iterating) / RWM (not iterating) | `Hijacked<T>` | ❌ During iteration / ✅ Outside iteration |
| `List<T>` (.consume) | RWM                                  | `T` (owned)   | ✅ Consuming - empties list               |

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

### Migratable Operation Rules

**Rule:** Migratable operations are **banned during iteration** for all tokens (Viewed, Hijacked). Outside iteration,
exclusive tokens (Hijacked) have RWM permission and can perform migratable operations.

**Migratable methods** are those that can relocate container buffers (push, pop, remove, resize, etc.). The compiler
automatically infers which methods are migratable by analyzing whether they can trigger `DynamicSlice` buffer
relocation.

For details on how migratable inference works,
see [RazorForge Compiler Analysis - Migratable Modification Inference](RazorForge-Compiler-Analysis#migratable-modification-inference).

**Enforcement:**

```razorforge
# ✅ ALLOWED - Exclusive tokens can call migratable methods OUTSIDE iteration
hijacking list as h {
    h.push(new_item)   # ✅ OK - not iterating, exclusive access (RWM permission)
    h.pop()            # ✅ OK - not iterating, exclusive access
    h.remove(0)        # ✅ OK - not iterating, exclusive access
    h[0] = new_value   # ✅ OK - write operation

    # ❌ BANNED - Migratable methods during iteration
    for item in h {
        item.mutate()     # ✅ OK - element mutation
        h[0] = new_value  # ✅ OK - write operation
        # h.push(x)       # ❌ BANNED - would relocate buffer, invalidating iterator
    }

    h.push(another)    # ✅ OK again - iteration finished (RWM permission)
}

# ❌ BANNED - Read-only tokens never allow migratable operations
viewing list as v {
    # v.push(x)  # ❌ Compile error - read-only token
    show(v[0])  # ✅ OK - read-only access
}

# ✅ ALLOWED - Owned containers always allow migratable operations
list.push(new_item)
list.pop()
list.remove(0)

# ✅ ALLOWED - Consuming iteration (RWM permission)
var kept: List<Node> = List()
for item in list.consume() {
    if condition(item) {
        kept.push(item)  # Keep this one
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
        me.items.push(item)  # ✅ Direct field access, not a token, always RWM
    }
    ```

### Iterator Summary

Single-threaded iterator system:

- ✅ **R/RW/RWM permissions** - clear what each iterator can do based on token type and iteration state
- ✅ **Automatic token propagation** - iterator yields match container token
- ✅ **Migratable inference** - compiler detects buffer relocation operations automatically
- ✅ **Buffer lock during iteration** - prevents iterator invalidation from buffer relocation
- ✅ **Explicit consuming iteration** - via `.consume()` method
- ✅ **Compile-time safe** - violations caught at compile time

For multi-threaded iteration (`Inspected<T>`, `Seized<T>`),
see [RazorForge Concurrency Model](RazorForge-Concurrency-Model).

---

## Common Patterns

### Building Collections

```razorforge
# Option 1: Build and populate
let list: List<Node> = List()
list.push(Node(1))
list.push(Node(2))
list.push(Node(3))

# Option 2: Use array literal with .consume()
let list: List<Node> = [
    Node(1).consume(),
    Node(2).consume(),
    Node(3).consume()
]
```

### Filter Pattern

```razorforge
# Filter using consuming iteration
let original: List<Node> = build_list()
var filtered: List<Node> = List()

for item in original.consume() {
    if item.value > 10 {
        filtered.push(item)  # Transfer ownership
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

for node in nodes.consume() {
    let processed = ProcessedNode(data: node.value * 2)
    transformed.push(processed)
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
# Create list of retained elements
let list: List<Retained<Node>> = List()
let node = Node(42)
list.push(node.retain())  # node invalidated

# Access through retained references
hijacking list as h {
    h[0].value = 100  # Direct access through Retained
}

# Retained elements can be cloned
let copy = list.view()[0]  # Clones the Retained reference
```

---

## Summary

RazorForge's container and iterator model provides:

✅ **Clear ownership** - Containers own contents by default, explicit `.consume()` for transfers
✅ **Type-safe keys** - Only records can be dict keys (value semantics)
✅ **Permission levels** - R/RW/RWM clearly define what each iterator can do
✅ **Migratable safety** - Buffer relocation banned during iteration (automatic inference)
✅ **Predictable iteration** - Buffer is locked during iteration to prevent invalidation
✅ **Flexible access** - Direct ownership, reference counting, or borrowing as needed
✅ **Compile-time enforcement** - All violations caught before runtime

**The Mental Model:** Containers are vaults that own their contents. You can borrow to peek inside (R), borrow to modify
contents in-place (RW), or transfer everything out with full relocation rights (RWM). The buffer is locked while you're
iterating to prevent accidents.
