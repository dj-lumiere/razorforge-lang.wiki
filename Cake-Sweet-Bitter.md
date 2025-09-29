# Cake Sweet vs Bitter Modes

## Sweet Mode (Default)

The default mode for Cake—safe, automatic, and developer-friendly.

### Features

- Automatic memory management
- Arbitrary precision Integer/Decimal
- No manual memory operations
- Simple error handling with `unless`

### Example

```cake
recipe process_data(items: List<Data>):
    let results = List<Result>()
    
    for item in items:
        unless item.is_valid():
            display("Skipping invalid item")
            continue
        
        results.push(transform(item))
    
    return results
```

### Concurrency Features

Sweet mode has full concurrency support:

- `suspended` recipes and `waitfor` for async
- `spawn_task` for concurrent execution
- Channels for message passing
- `shared` keyword for thread-safe entities

## Bitter Mode

Access RazorForge features when you need performance or control. The `bitter` modifier is **social signaling**, not
a technical restriction:

- **Sweet recipe**: "I just want it to work"
- **Bitter recipe**: "I need control and performance"

### Enabling Bitter Mode

import `razorforge_subsystem` and start the recipe with `bitter` keyword.

```cake
import razorforge_subsystem

bitter recipe low_level_processing():
    # RazorForge features available here
```

## What's Available in Bitter Recipes

### Fixed-Width Types

```cake
bitter recipe calculate():
    let x: s32 = 42           # 32-bit integer
    let y: f64 = 3.14159      # 64-bit float
    let z: d64 = 0.1          # Decimal float (exact 0.1)
```

### RazorForge Interop

```cake
import razorforge_subsystem

bitter recipe call_razorforge():
    # Can call RazorForge modules that use manual tokens
    let result = razorforge_module.process(data)
    # But Cake itself never uses token syntax
```

**What Bitter Mode Does NOT Give You:**

- No manual token operations (`share!`, `hijack!`, etc.)
- No `Hijacked<T>`, `Shared<T>` type syntax
- Memory management remains automatic

Bitter mode is for:

- Using fixed-width numeric types
- Calling RazorForge libraries
- Performance-critical numeric code

For thread-safety in Cake, use the `shared` keyword (available in both Sweet and Bitter modes).

## Code Review Culture

The modifiers create natural conversations:

- "Why is this recipe bitter?"
- "Could this be rewritten as sweet?"

## When to Use Which Mode

### Stay in Sweet Mode For:

- Web applications
- Scripts and tools
- Data processing
- Most everyday programming

### Use Bitter Mode For:

- Performance-critical sections
- Fixed-width numeric operations
- Direct memory control
- Interfacing with RazorForge libraries
