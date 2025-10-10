# Cake Overview

## Philosophy

Cake is an application programming language designed for developer happiness and productivity. It provides:

- **Automatic memory management**: Reference counting with cycle detection
- **Arbitrary-precision by default**: No integer overflow surprises
- **Full concurrency support**: Built-in async/await and threading
- **Type safety**: Static types with inference
- **Native performance**: AOT compilation to machine code

## Core Features

### Automatic Memory Management

Entities use reference counting automatically. No manual token management required:

```cake
entity Document:
    title: Text
    content: Text

let doc = Document("Title", "Content")
let copy = doc  # Automatic reference counting
```

For thread-safe sharing, use the `shared` keyword:

```cake
shared let cache = Dict<Text, Data>()
spawn_task(worker, cache)  # Safe to share across tasks
```

See [Cake Concurrency Model](https://github.com/dj-lumiere/razorforge-lang/wiki/Cake-Concurrency-Model) for details.

### Numeric Types

Default to arbitrary-precision for safety:

```cake
let big = 999999999999999999999999  # Integer (arbitrary precision)
let precise = 0.1 + 0.2             # Decimal (exact 0.3)
```

Fixed-width types available via import when needed:

```cake
import std/numerics/{s32, f64}

recipe calculate() -> s32:
    let x: s32 = 42
    let y: f64 = 3.14
    return x
```

### Concurrency

Built-in async/await and threading:

```cake
suspended recipe fetch_user(id: Integer) -> Result<User>:
    let response = waitfor http.get(f"/users/{id}")
    unless response:
        return Error("Network error")
    return parse_user(response)

# Spawn concurrent tasks
spawn_task(worker, data)
```

See [Cake Concurrency Model](https://github.com/dj-lumiere/razorforge-lang/wiki/Cake-Concurrency-Model) for full
details.

### Collections and Text

Rich standard library:

```cake
let items = List<Integer>()
let lookup = Dict<Chunk, User>()
let unique = Set<Chunk>()

let message = "Hello, world!"
message[0] = 'h'  # Text is mutable
```

## RazorForge Interop

Call RazorForge libraries when you need systems-level control:

```cake
import razorforge_subsystem
import my_razorforge_lib

recipe process():
    let result = my_razorforge_lib.low_level_operation(data)
```

Cake handles the memory management boundary automatically.

## When to Use Cake

Use Cake for:

- Web applications and APIs
- CLI tools and scripts
- Data processing
- Business logic
- Rapid prototyping

Use RazorForge when you need:

- Manual memory control
- Systems programming
- Performance-critical hot paths
- Device drivers or embedded systems

See [Choosing Between Languages](https://github.com/dj-lumiere/razorforge-lang/wiki/Choosing-Language) for detailed
comparison.
