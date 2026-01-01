# Suflae Design Philosophy

## Overview

This document explains the **design philosophy** behind Suflae and how it differs from RazorForge.

**Core Philosophy:** "Just Write Code"

Suflae removes barriers between you and your logic. Memory, concurrency, and reflection are handled automatically so you
can focus on solving problems.

**Related documentation:**

- [Philosophy](Philosophy) - Overall language family philosophy
- [RazorForge Design Philosophy](RazorForge-Design-Philosophy) - RazorForge-specific philosophy
- [Suflae Memory Model](Suflae-Memory-Model) - How GC works in Suflae

---

## Table of Contents

- [Memory: Freedom Through GC](#memory-freedom-through-gc)
- [Concurrency: Actors Over Locks](#concurrency-actors-over-locks)
- [Reflection: Know Thyself](#reflection-know-thyself)
- [Numerics: Correctness Over Speed](#numerics-correctness-over-speed)
- [Syntax: Less Is More](#syntax-less-is-more)
- [Static Typing: The Pragmatic Choice](#static-typing-the-pragmatic-choice)
- [No Unsafe Escape Hatch](#no-unsafe-escape-hatch)
- [Comparison with RazorForge](#comparison-with-razorforge)

---

## Memory: Freedom Through GC

### GC Is Freedom, Not Overhead

Many developers see garbage collection as a performance tax. We see it as **freedom from cognitive load**.

**What you don't think about in Suflae:**

- Who owns this object?
- When does it get destroyed?
- Did I create a cycle?
- Is this reference still valid?

**The trade-off is explicit:**

| Cost                          | Benefit                            |
|-------------------------------|------------------------------------|
| Occasional GC pauses (1-10ms) | Never think about memory           |
| Slightly higher memory usage  | No memory leaks, no use-after-free |
| Less predictable latency      | Faster development, fewer bugs     |

**Philosophy:** The mental overhead of manual memory management costs more (in developer time and bugs) than GC pauses
cost in runtime.

### No Tokens, No Handles, No Invalidation

RazorForge has `Viewed<T>`, `Hijacked<T>`, `Shared<T>`, `Tracked<T>`, deadrefs, and explicit cleanup points.

Suflae has... objects. You create them, you use them, they go away when nothing references them.

```suflae
let user = User(name: "Alice")
let copy = user  # Just a reference, both valid
process(user)    # Still valid
show(user.name)  # Still valid
# Eventually GC cleans up when nothing references it
```

**No deadrefs. No invalidation. No thinking about lifetimes.**

---

## Concurrency: Actors Over Locks

### Why Actors?

Locks are hard:

- Deadlocks from lock ordering
- Forgotten unlocks
- Races from incorrect locking
- Performance tuning is manual

Actors are simple:

- No shared mutable state
- Messages are processed sequentially
- No deadlocks (by design)
- Automatic scheduling

### How It Works

```suflae
let counter = Counter(value: 0).share()

# These are messages, not direct calls
counter.increment()  # Fire-and-forget
counter.increment()
let value = counter.get_value()  # Waits for reply
```

**Under the hood:**

1. `.share()` spawns an actor with a message queue
2. Method calls become messages
3. Actor processes messages one at a time
4. Returning methods wait for reply; void methods don't

### No Lock Scope, No Problem

RazorForge requires explicit lock scopes:

```razorforge
seizing counter as c {
    c.increment()
    c.increment()
}
```

Suflae doesn't expose lock scope because **there are no locks**. Each message is atomic.

**Trade-off:** Less batching control, but also less opportunity for lock-related bugs.

---

## Reflection: Know Thyself

### Automatic Runtime Metadata

Every Suflae type has reflection data automatically:

```suflae
let user = User(name: "Alice", age: 30)

# Runtime type information
show(user.type_name())  # "User"

# Field introspection
for field in user.fields():
    show(f"{field.name}: {field.value}")
```

**What reflection enables:**

- Serialization/deserialization without boilerplate
- Debug printing of any object
- Dynamic dispatch and plugin systems
- Testing frameworks that inspect internals
- ORM-style database mapping

### RazorForge Comparison

RazorForge has opt-in reflection (performance cost must be explicit). Suflae pays the cost by default because:

1. Application code typically needs reflection
2. The cost is small relative to GC overhead
3. It enables powerful tooling out of the box

---

## Numerics: Correctness Over Speed

### Arbitrary Precision by Default

```suflae
let big = 999999999999999999999999999999
let result = big * big  # Works correctly, no overflow
```

| Type     | Suflae Default                  | RazorForge Equivalent        |
|----------|---------------------------------|------------------------------|
| Integers | `Integer` (arbitrary precision) | `S32`, `S64`, etc. (fixed)   |
| Decimals | `Decimal` (exact)               | `D32`, `D64`, `D128` (fixed) |

### Why This Matters

**Financial calculations:**

```suflae
let price = Decimal("19.99")
let tax = price * Decimal("0.0825")
# Exact decimal math, no floating-point surprises
```

**Large numbers:**

```suflae
let factorial_100 = factorial(100)
# 158-digit number, no overflow
```

### The Trade-off

| Cost                             | Benefit                    |
|----------------------------------|----------------------------|
| Slower than fixed-width integers | Never worry about overflow |
| More memory per number           | Exact results for any size |
| Not suitable for tight loops     | Correctness by default     |

**Philosophy:** Most application code doesn't need nanosecond arithmetic. Correctness matters more than speed.

### Need Speed? Use Fixed-Width Types

Suflae fully supports RazorForge's fixed-width numeric types when performance matters:

```suflae
# Arbitrary precision (default, safe)
let big: Integer = 999999999999999999999

# Fixed-width (fast, but can overflow)
let x: S32 = 42
let y: U64 = 1000000
let pi: F64 = 3.14159
let price: D128 = 19.99d128
```

| Type Family              | Examples      | Use When                                                   |
|--------------------------|---------------|------------------------------------------------------------|
| `Integer`, `Decimal`     | Default       | Correctness matters, size unknown                          |
| `S8`-`S128`, `U8`-`U128` | `S32`, `U64`  | Performance-critical integer math                          |
| `F16`-`F128`             | `F32`, `F64`  | Scientific/graphics computation                            |
| `D32`-`D128`             | `D64`, `D128` | IEEE 754 decimal floating point (financial, exact base-10) |

**You don't need RazorForge just for fast math.** Use fixed-width types in Suflae when you know your bounds.

---

## Syntax: Less Is More

### Indentation Over Braces

Suflae uses indentation because **braces would be noise**.

**RazorForge needs braces** - they mark cleanup points:

```razorforge
viewing buffer from data {
    use(buffer)
}  # <- buffer dies here, brace is semantic
```

**Suflae doesn't need cleanup points** - GC handles it:

```suflae
let buffer = data.get()
use(buffer)
# No cleanup to mark, brace would be pure noise
```

### No Memory Keywords

These RazorForge keywords don't exist in Suflae:

- `danger` / `danger!`
- `viewing` / `hijacking`
- `inspecting` / `seizing`
- `resident`
- `consume!`

**If a concept doesn't exist, neither does its keyword.**

### Clean, Python-Like Feel

```suflae
entity User:
    name: Text
    age: Integer

    routine greet():
        show(f"Hello, {me.name}!")

routine start():
    let user = User(name: "Alice", age: 30)
    user.greet()
```

---

## Static Typing: The Pragmatic Choice

### We Considered Dynamic Typing

Dynamic typing would make Suflae feel more "scripty":

```python
# Hypothetical dynamic Suflae
def process(x):
    return x.value * 2  # What is x? Who knows!
```

### Why We Kept Static Types

**Interop with RazorForge requires it:**

```
Dynamic Suflae + Static RazorForge = Broken Interop
```

RazorForge needs exact types at compile time for memory layout, token semantics, and zero-cost abstractions. Dynamic
Suflae couldn't call RazorForge safely.

**Static typing catches bugs:**

```suflae
routine process(user: User) -> Text:
    return user.nmae  # Typo caught at compile time, not runtime
```

**Large applications need stability:**

Dynamic typing works for scripts. Production applications benefit from compile-time guarantees.

### Suflae Still Feels Easy

Static typing doesn't mean verbose:

```suflae
# Type inference handles most cases
let users = [User(name: "Alice"), User(name: "Bob")]
let names = users.select(u => u.name)  # Types inferred
```

**The "easy" feeling comes from:**

- GC (no memory thinking)
- Actors (no concurrency thinking)
- Type inference (less annotation)
- Clean syntax (less noise)

**Not from dynamic typing.**

---

## No Unsafe Escape Hatch

### Suflae Is Always Safe

RazorForge has `danger!` blocks for when you need zero-cost operations:

```razorforge
danger! {
    let ptr = Snatched<Byte>(addr)
    # Raw memory access
}
```

**Suflae has no equivalent.** There is no way to:

- Access raw memory
- Bypass bounds checks
- Create dangling references
- Cause undefined behavior

### If You Need Unsafe, Use RazorForge

This is intentional. Suflae is for applications where safety trumps performance.

**Need unsafe operations?**

1. Write that code in RazorForge
2. Call it from Suflae via interop
3. Keep the unsafe code isolated

**Philosophy:** Suflae should be impossible to crash through normal code. If you need footguns, you've outgrown Suflae
for that particular task.

---

## Comparison with RazorForge

| Aspect           | Suflae                            | RazorForge                         |
|------------------|-----------------------------------|------------------------------------|
| **Memory**       | GC (automatic)                    | Manual (tokens, handles)           |
| **Concurrency**  | Actors (automatic)                | Locks (explicit)                   |
| **Reflection**   | Always available                  | Opt-in                             |
| **Numerics**     | Arbitrary precision               | Fixed-width                        |
| **Syntax**       | Indentation                       | Braces                             |
| **Unsafe**       | Not available                     | `danger!` blocks                   |
| **Mental model** | "Just write code"                 | "Who owns this?"                   |
| **Best for**     | Applications, scripts, prototypes | Systems, drivers, games, real-time |

### When to Choose Suflae

- Building web services, CLI tools, or applications
- Prototyping ideas quickly
- Team has less systems programming experience
- Correctness matters more than performance
- You want to focus on logic, not memory

### When to Choose RazorForge

- Building systems software, drivers, or embedded
- Need predictable latency (no GC pauses)
- Performance-critical code paths
- Need fine-grained memory control
- Building the "hot path" that Suflae calls into

---

## Summary

Suflae's philosophy is **remove barriers**:

| Barrier                | How Suflae Removes It         |
|------------------------|-------------------------------|
| Memory management      | GC handles it                 |
| Concurrency complexity | Actors handle it              |
| Runtime introspection  | Reflection by default         |
| Integer overflow       | Arbitrary precision           |
| Syntax noise           | Indentation, minimal keywords |
| Unsafe footguns        | No escape hatch               |

**The cost is explicit:** GC pauses, actor overhead, slower numerics.

**The benefit is freedom:** Focus on your problem, not the language.

---

**Suflae is the language we wished existed for application development:**

- Fast to write
- Hard to break
- Easy to read
- Fun to use

If you need more control, RazorForge is right there—same ecosystem, seamless interop.

---

## See Also

- **[Philosophy](Philosophy)** - Overall language family philosophy
- **[RazorForge Design Philosophy](RazorForge-Design-Philosophy)** - Why RazorForge works the way it does
- **[Choosing Language](Choosing-Language)** - Decide between Suflae and RazorForge
- **[Suflae Memory Model](Suflae-Memory-Model)** - How GC works in detail
