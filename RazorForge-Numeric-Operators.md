# Numeric Operators in RazorForge

## Overview

RazorForge provides comprehensive numeric operators for all numeric types, with different safety guarantees and overflow
behaviors. The language supports traditional arithmetic operators along with overflow-aware variants for system-level
programming.

## Operator Categories

### Basic Arithmetic Operators

| Operator | Name           | Description                               |
|----------|----------------|-------------------------------------------|
| `+`      | Addition       | Standard addition                         |
| `-`      | Subtraction    | Standard subtraction                      |
| `*`      | Multiplication | Standard multiplication                   |
| `/`      | Division       | True division (floats and decimals only)  |
| `//`     | Floor Division | Integer division (quotient only)          |
| `%`      | Remainder      | Euclidean remainder (always non-negative) |
| `**`     | Power          | Exponentiation                            |

### Overflow-Aware Variants

For signed and unsigned integer types (`S8`, `S16`, `S32`, `S64`, `S128`, `U8`, `U16`, `U32`, `U64`, `U128`):

| Suffix | Name       | Behavior                             |
|--------|------------|--------------------------------------|
| `%`    | Wrapping   | Wrap around on overflow              |
| `^`    | Saturating | Clamp to type's min/max values       |
| `?`    | Checked    | Return `Maybe<T>` (None on overflow) |

## Type-Specific Behavior

### Fixed-Width Integer Types

```razorforge
# Default behavior (crashing on overflow)
let a: S32 = 2_000_000_000
let b: S32 = 2_000_000_000
let crash = a + b  # Crashes: overflow detected

# Wrapping arithmetic (like C/Rust)
let wrap = a +% b  # Wraps to negative value

# Saturating arithmetic
let sat = a +^ b   # Clamps to S32_MAX (2,147,483,647)

# Checked arithmetic
let safe = a +? b  # Returns None
```

### Floating Point Types

```razorforge
# Binary floating point (F16, F32, F64, F128)
let x: F64 = 3.14159
let y: F64 = 2.71828
let result = x * y + 1.0  # Standard IEEE 754 arithmetic

# Decimal floating point (D32, D64, D128)
let price: D64 = 19.99
let tax: D64 = 0.08
let total = price * (1.0 + tax)  # Exact decimal arithmetic, no binary rounding
```

### System Types

```razorforge
# System types always use wrapping arithmetic
let addr: UAddr = 0xFFFF_FFFF_FFFF_FFFF
let next = addr +% 1  # Wraps to 0x0000_0000_0000_0000

# Only wrapping variants are available for sys types
let offset: SAddr = -1000
let adjusted = addr +% offset  # UAddr dominates type coercion
```

## Division Operations

### True Division (`/`)

The `/` operator is a **compile error** for native integer types - must use `//` instead:

```razorforge
# Native integer types - / is NOT supported
let x: S32 = 7
let y: S32 = 3

# ❌ COMPILE ERROR - / not supported for native integers
# let result = x / y  # ERROR: Use // for integer division

# ✅ CORRECT - Use // for floor division
let quotient = x // y  # 2 (floor division)
```

For floating point types, `/` performs exact division:

```razorforge
# Binary floating point division (F16, F32, F64, F128)
let x: F64 = 7.0
let y: F64 = 3.0
let quotient = x / y  # 2.333... (IEEE 754 double)

# Floating point division by zero produces infinity/NaN
let inf = 1.0 / 0.0    # +Infinity
let neg_inf = -1.0 / 0.0  # -Infinity
let nan = 0.0 / 0.0    # NaN
```

### Summary of `/` Operator Support

| Type Category                                | `/` Support | Returns           | Notes                  |
|----------------------------------------------|-------------|-------------------|------------------------|
| Native integers (`S8`-`S128`, `U8`-`U128`)   | No          | Compile Error     | Must use `//` instead  |
| Floating point (`F16`, `F32`, `F64`, `F128`) | Yes         | Same float type   | IEEE 754 division      |
| Decimal (`D32`, `D64`, `D128`)               | Yes         | Same decimal type | Exact decimal division |
| System types (`UAddr`, `SAddr`)              | No          | Compile Error     | Must use `//`          |

### Floor Division (`//`)

Returns the quotient using Euclidean division:

```razorforge
# Positive numbers
let quot1 = 7 // 3    # 2

# Mixed signs (Euclidean division)
let quot2 = -7 // 3   # -3 (not -2 like C)
let quot3 = 7 // -3   # -2
let quot4 = -7 // -3  # 2

# Division by zero throws DivideByZeroError
let error = 7 // 0    # Throws DivideByZeroError at runtime

# With overflow variants
let big: S32 = S32_MAX
let safe_quot = big //? 1  # S32_MAX
let safe_quot2 = big //? -1  # None
let zero_div = 7 //? 0  # None (checked division by zero)
```

### Remainder (`%`)

Returns the Euclidean remainder (always non-negative):

```razorforge
# Positive dividend
let rem1 = 7 % 3     # 1
let rem2 = 8 % 3     # 2

# Negative dividend (Euclidean remainder)
let rem3 = -7 % 3    # 2 (not -1 like C)
let rem4 = -8 % 3    # 1 (not -2 like C)

# The invariant: a == (a // b) * b + (a % b)
# And remainder is always: 0 <= (a % b) < |b|
```

## Operator Precedence

From highest to lowest precedence:

1. `**` (Power)—Right associative
2. Unary `+`, `-` (Sign)
3. `*`, `/`, `//`, `%` (Multiplicative) - Left associative
4. `+`, `-` (Additive)—Left associative

```razorforge
# Examples of precedence
let result1 = 2 + 3 * 4      # 14 (not 20)
let result2 = 2 ** 3 ** 2    # 512 (2^(3^2), not (2^3)^2)
let result3 = -2 ** 2        # -4 (-(2^2), not (-2)^2)
```

## Type Coercion Rules

### Exact Type Matching Required

Fixed-width numeric types require exact matching:

```razorforge
# Same types work fine
let a: S32 = 100
let b: S32 = 200
let result = a + b  # S32 (same type)

# Different bit widths require explicit conversion
let x: S8 = 100
let y: S32 = 200
# let error = x + y    # Compile error: S8 and S32 are incompatible
let correct = S32(x) + y  # OK: explicit conversion
```

### System Type Dominance

System types (`UAddr`, `SAddr`) dominate all other numeric types:

```razorforge
# System types win in mixed operations
let x: U64 = 1000
let y: UAddr = 2000
let addr = x + y    # UAddr (system type dominates)

let a: S32 = 42
let b: SAddr = -100
let offset = a + b  # SAddr (system type dominates)
```

## Advanced Examples

### Safe Arithmetic Patterns

```razorforge
routine safe_multiply(a: S32, b: S32) -> Maybe<S32> {
    return a *? b
}

routine saturating_add_list(arr: List<U8>) -> U8 {
    let sum: U8 = 0
    for value in arr {
        sum = sum +^ value  # Never overflows, clamps to 255
    }
    return sum
}
```

### Performance-Critical Code

```razorforge
# Use wrapping arithmetic for performance when overflow is acceptable
routine hash_combine(a: UAddr, b: UAddr) -> UAddr {
    return a +% (b *% 0x9e3779b9)  # Golden ratio hash mixing
}

# Use system types for pointer arithmetic
routine array_offset(base: UAddr, index: UAddr, size: UAddr) -> UAddr {
    return base +% (index *% size)  # Address calculation
}
```

## Important Notes

1. **Default Overflow Behavior**: Most integer operations panic on overflow for safety
2. **Euclidean Division**: Unlike C/Python, `//` and `%` use Euclidean division
3. **System Type Dominance**: `UAddr` and `SAddr` always dominate type coercion
4. **No Implicit Conversions**: Binary and decimal floats require explicit conversion
5. **Performance Variants**: Use `%` suffix for maximum performance when overflow is acceptable

## See Also

- [RazorForge Numeric Types](RazorForge-Numeric-Types.md) - Numeric type system
- [RazorForge Comparison Operators](RazorForge-Comparison-Operators.md) - Comparison operations
- [Suflae Numeric Operators](Suflae-Numeric-Operators.md) - Suflae version
