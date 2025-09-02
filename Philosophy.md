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
let data = List<i32>()
let shared = data.share!()  # Explicit RC creation via method chaining
```

**Cake**: Automatic because most developers shouldn't worry about memory

```cake
let data = List<Integer>()
let shared = data  # Automatic RC + incremental GC for cycles
```

### Compilation Strategy

Both languages use:

- **AOT Compilation** for production (native performance)
- **Live Compilation** for REPL/development (instant feedback)
- **LLVM Backend** for optimizations

### Error Handling Philosophy

Both languages use **unhappy-first pattern** - handle errors before happy path:

- **RazorForge**: Result types with no wrappers, check errors first
- **Cake**: unless pattern and nullable types (T?)