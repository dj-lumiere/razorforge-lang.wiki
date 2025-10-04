# Design Philosophy

## Core Principles

### RazorForge Philosophy

**"New Generation Programming Language for Hi-Tech People"**

- **Explicit over Implicit**: Every operation is visible and intentional
- **Zero-cost Abstractions**: You don't pay for what you don't use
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

**Cake**: Automatic in ALL modes - no manual token operations ever

```cake
# Sweet mode
let data = List<Integer>()
let shared = data  # Automatic RC

# Bitter mode  
bitter recipe process():
    let data = List<Integer>()
    let shared = data  # Still automatic RC
    # Bitter gives fixed-width types, not token control
```

Even when calling RazorForge from Cake Bitter, the memory management boundary is handled automatically at the FFI layer.

## Performance Philosophy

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
