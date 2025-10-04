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

### Fixed-Width Types

```cake
recipe calculate():
    let x: s32 = 42           # 32-bit integer
    let y: f64 = 3.14159      # 64-bit float
    let z: d64 = 0.1          # Decimal float (exact 0.1)
```

### RazorForge Interop

```cake
import razorforge_subsystem

recipe call_razorforge():
    # Can call RazorForge modules that use manual tokens
    let result = razorforge_module.process(data)
    # But Cake itself never uses token syntax
```

For thread-safety in Cake, use the `shared` keyword.
