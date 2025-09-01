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
            write(''Skipping invalid item'')
            continue
        
        results.push(transform(item))
    
    return results
```

## Bitter Mode

Access RazorForge features when you need performance or control.

### Enabling Bitter Mode
```cake
import razorforge_subsystem

bitter recipe low_level_processing():
    # RazorForge features available here
```

### Available in Bitter Mode

#### Fixed-Width Types
```cake
bitter recipe calculate():
    let x: i32 = 42
    let y: f64 = 3.14159
    let z: d64 = 0.1  # Decimal float - exact 0.1
```

#### Memory Operations
```cake
bitter recipe memory_control():
    let data = List<Integer>()
    let shared = data.share!()  # Explicit RC via method chaining
    let weak = shared.track!()  # Weak reference
```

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