# Type System

## Overview

Both languages have strong, static type systems but with different philosophies:

- **RazorForge**: Explicit types, no universal root, no implicit conversions
- **Cake**: Everything inherits from CakeObject, automatic conversions

## Value Types vs Reference Types

See [Struct vs Class](Struct-vs-Class.md) for detailed information about value and reference semantics.

## Type Hierarchy

### Cake Type Hierarchy

```
CakeObject (root)
├── Integer
├── Decimal  
├── Fraction
├── Boolean
├── Text
├── List<T>
├── Dict<K,V>
├── Set<T>
└── (all user classes)
```

### RazorForge Type Categories

- **Numeric Types**
    - Signed fixed-size integers: `i8`, `i16`, `i32`, `i64`, `i128`
    - Unsigned fixed-size integers: `u8`, `u16`, `u32`, `u64`, `u128`
    - IEEE754 binary floating point numbers: `f16`, `f32`, `f64`, `f128`
    - IEEE754 decimal floating point numbers: `d32`, `d64`, `d128`
    - System specific integers: `isys`, `usys`
- **Text Types**: `Text`, `Text8`, `Text16`, `Text32`, `Bytes`
- **Memory Wrappers**: `Stolen<T>`, `Hijacked<T>`, `Shared<T>`, `Tracked<T>`, `Referred<T>`
- **Variants**: `Option<T>`, `Result<T>`
- **Collections**: `List<T>`, `Dict<K,V>`, etc.

## No Implicit Type Conversions

**Important**: No types are allowed to interoperate without explicit conversion.

```razorforge
let x: i32 = 42
let y: i64 = 100
# let z = x + y  # ERROR: Cannot add i32 and i64
let z = x.i64() + y  # OK: Explicit conversion
```

However, cake's `Integer`, `Decimal`, `Fraction` is exception, and the tier is `Decimal` > `Fraction` > `Integer`.

```cake
let a: Integer = 42
let b: Decimal = 3.14
let c = a + b  # Returns Decimal
```

## Nullable Types

Both languages use `?` suffix for nullable types:

### Cake

```cake
let maybe_value: Integer? = try_get_value()
unless maybe_value:
    write(''No value!'')
    return
# maybe_value is auto-unwrapped here
```

### RazorForge

```razorforge
let maybe_value: i32? = try_get_value()
unless maybe_value:
    write(''No value!'')
    return
# maybe_value is auto-unwrapped here

# Option<T> also available for compatibility
let opt: Option<i32> = try_something()
match opt {
    None => write(''Nothing''),
    value => write(value)  # Direct value
}
```