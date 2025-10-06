# Design Philosophy

## Core Principles

We prioritize **total development cost** over raw runtime performance.

### The Real Cost Equation

```
Total Cost = Dev Time + Maintenance Time + Runtime Cost + Bug Fixing
```

A program that runs 20% slower but:

- Takes half the time to write
- Has fewer bugs
- Is easier to maintain

...is cheaper overall.

### RazorForge Philosophy

**"New Generation Programming Language for Hi-Tech People"**

- **Explicit over Implicit**: Every operation is visible and intentional
- **Control**: Direct access to memory and hardware when needed
- **Safety with Escape Hatches**: Safe by default, but `danger!` blocks when required

### Cake Philosophy

**"Make Programming Sweet Again"**

- **Developer Happiness**: Writing code should be fun, not frustrating
- **Correctness by Default**: Integer/Decimal instead of overflow-prone fixed types
- **Automatic Memory Management**: Let the runtime handle the boring parts
- **Simplicity**: One obvious way to do things

## Design Decisions

### Why Two Languages Instead of One?

Most languages try to be everything to everyone and end up mediocre at everything. Instead:

- **Cake** optimizes for 95% of programming tasks where productivity matters most
- **RazorForge** optimizes for the 5% where you need absolute control
- They share the same runtime and can call each other seamlessly

### Memory Management Philosophy

**RazorForge**: Explicit operations because systems programmers need to know exactly when allocations happen

```razorforge
let data = List<s32>()
let shared = data.share!()  # Explicit RC creation
```

**Cake**: Automatic in ALL modes—no manual token operations ever

```cake
let data = List<Integer>()
let shared = data  # Automatic RC

recipe process():
    let data = List<Integer>()
    let shared = data  # Still automatic RC
    # Bitter gives fixed-width types, not token control
```

Even when calling RazorForge from Cake, the memory management boundary is handled automatically at the FFI layer.

### Naming Philosophy

We believe that better naming is achieved by prioritizing user intent over implementation details.

#### Naming Priority

1. **WHY (user intent)** - Default choice
    - Names should communicate the purpose or use case
    - Example: `SortedDict` tells you why you'd use it (need sorted keys)

2. **WHAT (semantic meaning)** - When WHY isn't clear enough
    - Names describe the semantic concept
    - Example: `Decimal` describes what it represents (decimal numbers)

3. **HOW (implementation)** - ONLY when:
    - Different HOWs are not substitutable (Liskov Substitution Principle fails)
    - Users must know which specific implementation
    - The HOW IS the distinguishing feature
    - Example: `SHA256Hash` vs `SHA512Hash` (different algorithms, not interchangeable)

#### Examples

##### Numeric Types

Justified by LSP - precision matters, types are not substitutable:

- `s32`, `f64`, `d128` ✓ Different precision levels
- `Integer`, `Decimal`, `Fraction` ✓ Different semantic meanings

##### Collections

WHY-focused naming - describes the use case:

- `List` ✓ Dynamic sequence of elements
- `Dict` ✓ Key-value mapping
- `Set` ✓ Collection of unique elements
- `SortedDict`, `SortedSet` ✓ Need ordered iteration
- `PriorityQueue` ✓ Priority-based access
- `Deque` ✓ Double-ended queue (access both ends)

##### Text Types

Encoding matters for FFI, LSP-justified HOW naming:

- `Text` ✓ Default UTF-32 representation
- `Text8`, `Text16` ✓ Specific encodings for I/O boundaries
- `Chunk<N>` ✓ Fixed-size, immutable text (inline storage)

##### Memory Tokens

WHY-focused - describes the ownership pattern:

- `Shared<T>` ✓ Shared ownership (reference counted)
- `Watched<T>` ✓ Non-owning observation (weak reference)
- `Hijacked<T>` ✓ Exclusive mutable control
- `ThreadShared<T>` ✓ Thread-safe shared ownership

##### Concurrency Primitives

WHY-focused - describes the intent:

- `spawn_task()` ✓ Create a concurrent task (green thread)
- `spawn_thread()` ✓ Create an OS thread (explicit parallelism)
- `channel()` ✓ Communication channel between tasks
- `waitfor` ✓ Suspend until async operation completes

---

This naming philosophy ensures that code is self-documenting - the names themselves explain when and why to use each
feature, rather than requiring users to understand implementation details.

### Our Trade-offs

**We accept:**

- Some compile-time overhead (type checking, optimization)
- Some runtime overhead (GC, bounds checking, RC)

**To reduce:**

- Cognitive load (no lifetime annotations in RazorForge)
- Development time (comprehensive stdlib, clear errors)
- Bug count (memory safety, type safety)
- Maintenance burden (explicit over implicit)

### When Performance Matters

For the rare cases where runtime cost dominates:

- RazorForge provides manual control
- `danger!` blocks disable safety checks
- FFI to C for maximum performance

But default to productivity. Optimize only when profiling proves it necessary.

### Compilation Strategy

Both languages use:

- **AOT Compilation** for production (native performance)
- **Live Compilation** for REPL/development (instant feedback)
- **LLVM Backend** for optimizations

### Error Handling Philosophy

Both languages use **unhappy-first pattern**—handle errors before happy path:

- **RazorForge**: Result types with no wrappers, check errors first
- **Cake**: unless pattern and nullable types (T?)
