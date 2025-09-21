# Cake Sweet vs Bitter Modes

## Sweet Mode (Default)

The default mode for Cake - safe, automatic, and developer-friendly.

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

### Memory Operations

```cake
bitter recipe memory_control():
    let data = List<Integer>()
    let shared = share!(data)      # Explicit RC
    let weak = watch!(shared)      # Weak reference
    let exclusive = hijack!(data)  # Exclusive access
```

### RazorForge Interop

```cake
import razorforge_subsystem

bitter recipe call_razorforge():
    # Can directly use RazorForge modules
    let result = razorforge_module.process!(data)
```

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