# RazorForge Design Philosophy

## Overview

This document explains the **design philosophy** behind RazorForge's memory model and how it compares to other systems
programming languages.

**Core Philosophy:**

- **Explicit over implicit** - Every memory operation is visible
- **Clear semantics** - Type determines behavior, no ambiguity
- **No hidden costs** - Performance implications are clear
- **Safety without annotations** - Compiler does the heavy lifting

**Related documentation:**

- [RazorForge Memory Model](RazorForge-Memory-Model) - Core memory management
- [RazorForge Compiler Analysis](RazorForge-Compiler-Analysis) - How the compiler infers behavior
- [Philosophy](Philosophy) - Overall language philosophy

---

## Table of Contents

- [Philosophy: Why This Works](#philosophy-why-this-works)
    - [No Lifetime Annotations Needed](#no-lifetime-annotations-needed)
    - [Containers as Owners](#containers-as-owners)
    - [Theatrical Memory Management](#theatrical-memory-management)
    - [Clear Mental Model](#clear-mental-model)
    - [The Invalidation Principle](#the-invalidation-principle)
- [Ownership Model: RazorForge vs Rust/C++](#ownership-model-razorforge-vs-rustc)
    - [Understanding Ownership Transfer](#understanding-ownership-transfer)
    - [The Three-Type System](#the-three-type-system)
    - [Rust's Conflated Approach](#rusts-conflated-approach)
    - [RazorForge's Explicit Separation](#razorforges-explicit-separation)
    - [How Ownership Transfer Works](#how-ownership-transfer-works)
    - [Key Similarities](#key-similarities)
    - [Key Differences](#key-differences)
    - [Container Semantics](#container-semantics)
    - [Why RazorForge's Approach Is Clearer](#why-razorforges-approach-is-clearer)
    - [Practical Example: Building a Linked List](#practical-example-building-a-linked-list)
    - [Memory Spaces: A Key Distinction](#memory-spaces-a-key-distinction)
- [Comparison with Other Languages](#comparison-with-other-languages)
- [Concurrency: RazorForge vs Suflae](#concurrency-razorforge-vs-suflae)
    - [Suflae: Automatic Actor Model](#suflae-automatic-actor-model)
    - [RazorForge: Explicit Locking](#razorforge-explicit-locking)
    - [Comparison Table](#comparison-table)
    - [When to Choose Each](#when-to-choose-each)
    - [Example: Shared Counter](#example-shared-counter)
- [Summary](#summary)

---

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
- Must explicitly use `Shared<T>` for reference-counted access

### Theatrical Memory Management

Every operation is dramatic and visible:

- **consume!** — Taking back what's yours
- **share** — Keeping your reference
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

---

## Ownership Model: RazorForge vs Rust/C++

### Understanding Ownership Transfer

**Key insight:** Both RazorForge and Rust use **handle copying + source invalidation**, but RazorForge provides clearer
semantics through explicit type separation.

### The Three-Type System

RazorForge distinguishes between three fundamental data organization patterns:

| Type       | Semantics | Size    | Memory Space         | Access Method             |
|------------|-----------|---------|----------------------|---------------------------|
| `record`   | Value     | Fixed   | Temporary preferred  | Direct                    |
| `resident` | Reference | Fixed   | Persistent preferred | Direct (globals)          |
| `entity`   | Reference | Dynamic | Dynamic              | Via tokens (.view/hijack) |

**This memory model applies specifically to entities.** Residents have reference semantics but use direct access for
globals, or can be wrapped in `Shared<T, Policy>` for multi-threaded use.

### Rust's Conflated Approach

Rust does not separate these concepts clearly:

```rust
// Same `struct` syntax, different semantics depending on usage
struct Point { x: F32, y: F32 }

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
    x: F32
    y: F32
}
let p1 = Point(x: 1.0, y: 2.0)
let p2 = p1  # Always copies

# Reference type (fixed size) - handle-based
resident Logger {
    var count: S32
}
global var logger = Logger(count: 0)
# Direct access - no tokens needed

# Reference type (dynamic size) - handle-based
entity Node {
    var value: S32
}
let node = Node(value: 42)
let shared = node.share()  # Explicit token creation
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
let shared = node.share()  # Copies handle into Shared<T> wrapper, invalidates node
# node is now deadref
```

**What happens:**

1. Entity handle (pointer to dynamic space) is **copied** into `Shared<T>` RC wrapper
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
vec.add_last(node);  // Copies Node into vec's buffer, invalidates 'node'
```

**RazorForge:**

```razorforge
let list: List<Node> = List()
let node = Node(value: 42)
list.add_last(node)  # Transfers handle to list, node becomes deadref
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
    var value: S32,
    var next: Shared<Node>?  # Shared wrapper for reference counting}

let node1 = Node(value: 1, next: none)
let node2 = Node(value: 2, next: node1.share())
# node1 invalidated, node2 has shared reference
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

---

## Comparison with Other Languages

| Feature                  | RazorForge (Reference Types)         | Rust                            | C++                   | Swift                 |
|--------------------------|--------------------------------------|---------------------------------|-----------------------|-----------------------|
| **Type Separation**      | Explicit (record/resident/entity)    | Conflated (struct + wrappers)   | Conflated             | Conflated             |
| **Ownership Transfer**   | `steal` keyword (explicit)           | Move (implicit)                 | Move (often implicit) | Value/Reference types |
| **Source Invalidation**  | Always explicit (deadref)            | Sometimes implicit (moved-from) | Never                 | Never                 |
| **Container Semantics**  | Handle transfer + invalidation       | Move by default                 | Copy/Move varies      | Copy/Reference        |
| **Mutable Borrow**       | `.hijack()` → `Hijacked<T>`          | `&mut T`                        | `T&` or `T*`          | `inout`               |
| **Immutable Borrow**     | `.view()` → `Viewed<T>`              | `&T`                            | `const T&`            | `let` binding         |
| **Reference Counting**   | `.share()` → `Shared<T>`             | `Rc<RefCell<T>>`                | `shared_ptr`          | `class` (ARC)         |
| **Weak References**      | `.track()` → `Tracked<T>`            | `Weak<T>`                       | `weak_ptr`            | `weak`                |
| **Lifetime Annotations** | ❌ Not needed!                        | ✅ Required                      | ❌ None                | ❌ None                |
| **Memory Safety**        | Compile-time + runtime               | Compile-time                    | Manual                | Runtime (ARC)         |
| **Memory Spaces**        | Named (temporary/dynamic/persistent) | Generic (stack/heap)            | Generic (stack/heap)  | Generic (stack/heap)  |

---

## Concurrency: RazorForge vs Suflae

RazorForge and Suflae take fundamentally different approaches to concurrent programming, reflecting their different
design philosophies.

### Suflae: Automatic Actor Model

Suflae uses an **automatic actor model** where shared state is managed transparently:

```suflae
let counter = Counter(value: 0).share()

# Method calls are messages
counter.increment()  # Automatic locking
counter.increment()
```

**Characteristics:**

- ✅ Simple syntax - looks like regular method calls
- ✅ Safe by default - automatic message passing prevents data races
- ⚠️ Hidden message-passing overhead - performance costs not visible
- ⚠️ No control over lock scope - can't batch operations
- ⚠️ Implicit synchronization - harder to reason about performance

**Philosophy:** Safety and simplicity over explicit control. The language handles all synchronization automatically.

### RazorForge: Explicit Locking

RazorForge uses **explicit locking** with visible lock scopes:

```razorforge
let counter = Counter(value: 0).share<Mutex>()

seizing counter as c {
    c.increment()
    c.increment()  # Both operations in same lock scope
}
```

**Characteristics:**

- ✅ Explicit lock scope - clear when locks are held
- ✅ Batch operations for performance - acquire once, do multiple operations
- ✅ No hidden overhead - synchronization costs are visible
- ✅ Full control over synchronization - choose policies, timeouts, etc.
- ⚠️ More verbose - requires explicit `seizing`/`inspecting` blocks

**Philosophy:** Explicitness and control over implicit magic. Performance implications should be visible.

### Comparison Table

| Aspect                  | Suflae (Actor Model)     | RazorForge (Explicit Locks) |
|-------------------------|--------------------------|-----------------------------|
| **Syntax**              | Implicit (method calls)  | Explicit (`seizing` blocks) |
| **Safety**              | Automatic                | Compiler-enforced           |
| **Performance costs**   | Hidden                   | Visible                     |
| **Lock scope control**  | No                       | Yes                         |
| **Batching operations** | No (each call = message) | Yes (multiple ops in scope) |
| **Timeout control**     | No                       | Yes (`try_seize`, timeouts) |
| **Poison recovery**     | No                       | Yes (`check_seize`)         |
| **Learning curve**      | Lower (automatic)        | Higher (explicit)           |
| **Performance tuning**  | Limited                  | Full control                |

### When to Choose Each

**Choose Suflae when:**

- Simplicity is paramount
- Performance is not critical
- You want automatic safety guarantees
- Team has less concurrency experience
- Prototyping or rapid development

**Choose RazorForge when:**

- Performance matters (systems programming, real-time)
- You need fine-grained control over synchronization
- Want to batch operations for efficiency
- Need timeout and poison recovery features
- Building low-level or high-performance systems

### Example: Shared Counter

**Suflae:**

```suflae
let counter = Counter(value: 0).share()

# Each call is a separate message
for i in 0 to 1000 {
    counter.increment()  # 1000 messages
}
```

**RazorForge:**

```razorforge
let counter = Counter(value: 0).share<Mutex>()

# Batch all increments in one lock acquisition
seizing counter as c {
    for i in 0 to 1000 {
        c.increment()  # All in same lock scope
    }
}
```

The RazorForge version acquires the lock **once** vs Suflae's 1000 message-passing operations.

---

## Syntax Serves Semantics

### Braces Mark Cleanup Points

RazorForge uses braces not for aesthetic reasons, but because **they have semantic meaning**.

```razorforge
viewing buffer from data {
    process(buffer)
}  # <- buffer DIES here. This brace is a cleanup point.
```

The closing `}` marks where:

- Tokens expire (`Viewed`, `Hijacked`, `Inspected`, `Seized`)
- Local variables are destroyed
- Reference counts decrement
- Locks release

**Braces are visibility, not decoration.** You need to SEE where cleanup happens.

### Why Not Indentation?

Suflae uses indentation because it has garbage collection—no cleanup points to mark.

```suflae
let buffer = data.get()
process(buffer)
# GC handles cleanup... eventually... who cares when
```

RazorForge programmers need to know EXACTLY when resources are released. Braces make that visible.

### Syntax Choices Reflect Semantics

| RazorForge Feature           | Why It Exists                          |
|------------------------------|----------------------------------------|
| Braces `{ }`                 | Mark scope boundaries = cleanup points |
| `viewing`/`hijacking` blocks | Make token lifetime explicit           |
| `danger!` block              | Clearly mark unsafe code regions       |
| `.share()`, `.consume!()`    | Make ownership transfer visible        |

**The principle:** If it affects resource lifetime, it must be visible in the syntax.

---

## RazorForge vs Suflae: Different Languages

RazorForge and Suflae are **different languages**, not modes or profiles.

### What They Share

- Compiler backend (engineering convenience)
- Type system concepts (`record`, `entity`, `choice`, `variant`, `protocol`)
- Seamless interop

### Why They're Different

| Aspect       | RazorForge                                              | Suflae                           |
|--------------|---------------------------------------------------------|----------------------------------|
| Syntax       | Braces (semantic)                                       | Indentation (no cleanup to show) |
| Memory       | Manual (tokens, handles)                                | GC (automatic)                   |
| Concurrency  | Locks (explicit scope)                                  | Actors (message passing)         |
| Mental model | "Who owns this? When does it die?"                      | "Just write code"                |
| Keywords     | `danger`, `viewing`, `hijacking`, `seizing`, `resident` | None of these                    |

**The writing experience is fundamentally different.** A RazorForge programmer thinks about ownership constantly. A
Suflae programmer doesn't.

### Static Typing: Non-Negotiable

RazorForge requires exact types at compile time for:

- Memory layout decisions
- Token semantics (what can a `Viewed<T>` do vs `Hijacked<T>`?)
- Zero-cost abstractions (no runtime type checks)
- Interop with Suflae (both must agree on types)

Dynamic typing would break the entire memory model.

---

## Summary

RazorForge's design philosophy centers on **clarity and explicitness**:

✅ **Explicit type separation** - `record`/`resident`/`entity` keywords make semantics clear
✅ **Accurate terminology** - "Invalidation" instead of misleading "move"
✅ **No lifetime annotations** - Forbid reference returns, eliminate lifetime complexity
✅ **Named memory spaces** - Predictable allocation behavior
✅ **Theatrical operations** - Every memory operation is visible (`.view()`, `.hijack()`, `.share()`)
✅ **The invalidation principle** - Source invalidation prevents confusion
✅ **No const correctness problem** - Automatic mutation and structural inference
✅ **Simple mental model** - Links, tokens, and ownership are easy to understand

**The Philosophy:**
Memory management should be **explicit but not verbose**. The compiler should infer what it can (mutation, structural
modifications), but memory operations should always be visible in the code. By separating types clearly and using
accurate terminology, RazorForge makes memory management easier to reason about without sacrificing safety or
performance.

**The Heist Theme:** Memory management as a coordinated heist — view the target, hijack control, share the loot,
track it, or just snatch it raw!
