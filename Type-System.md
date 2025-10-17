# Type System

## Overview

Both languages have strong, static type systems but with different philosophies:

- **RazorForge**: Explicit types, no universal root, no implicit conversions
- **Cake**: Everything inherits from CakeObject, automatic conversions

## Value Types vs Reference Types

See [Record vs Entity](https://github.com/dj-lumiere/razorforge-lang/wiki/Record-vs-Entity) for detailed information about value and reference semantics.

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
└── (all user entities)
```

### RazorForge Type Categories

- **Numeric Types**
    - Signed fixed-size integers: `s8`, `s16`, `s32`, `s64`, `s128`
    - Unsigned fixed-size integers: `u8`, `u16`, `u32`, `u64`, `u128`
    - IEEE754 binary floating point numbers: `f16`, `f32`, `f64`, `f128`
    - IEEE754 decimal floating point numbers: `d32`, `d64`, `d128`
    - System specific integers: `syssint`, `sysuint`
- **Text Types**: `Text`, `Text8`, `Text16`, `Chunk`
- **Memory Wrappers**: `Hijacked<T>`, `Shared<T>`, `Watched<T>`, `Referred<T>`
- **Variants**: `Maybe<T>`, `Result<T>`
- **Collections**: `List<T>`, `Dict<K,V>`, etc.

## No Implicit Type Conversions

**Important**: No types are allowed to interoperate without explicit conversion.

```razorforge
let x: s32 = 42
let y: s64 = 100
# let z = x + y  # ERROR: Cannot add s32 and s64
let z = x.s64() + y  # OK: Explicit conversion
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
    display("No value!")
    return
# maybe_value is auto-unwrapped here
```

### RazorForge

```razorforge
let maybe_value: s32? = try_get_value()
unless maybe_value:
    display("No value!")
    return
# maybe_value is auto-unwrapped here

# Maybe<T> also available for compatibility
let opt: Maybe<s32> = try_something()
whem opt {
    None => display("Nothing"),
    value => display(value)  # Direct value
}
```
