# Numeric Operators

## Overview

RazorForge provides comprehensive numeric operators for all numeric types, with different safety guarantees and overflow
behaviors. The language supports traditional arithmetic operators along with overflow-aware variants for system-level
programming.

## Operator Categories

### Basic Arithmetic Operators

| Operator | Name           | Description                                     |
|----------|----------------|-------------------------------------------------|
| `+`      | Addition       | Standard addition                               |
| `-`      | Subtraction    | Standard subtraction                            |
| `*`      | Multiplication | Standard multiplication                         |
| `/`      | Division       | True division (returns `Fraction` for integers) |
| `//`     | Floor Division | Integer division (quotient only)                |
| `%`      | Remainder      | Euclidean remainder (always non-negative)       |
| `**`     | Power          | Exponentiation                                  |

### Overflow-Aware Variants

For signed and unsigned integer types (`s8`, `s16`, `s32`, `s64`, `s128`, `u8`, `u16`, `u32`, `u64`, `u128`):

| Suffix | Name       | Behavior                             |
|--------|------------|--------------------------------------|
| `%`    | Wrapping   | Wrap around on overflow              |
| `^`    | Saturating | Clamp to type's min/max values       |
| `?`    | Checked    | Return `Maybe<T>` (None on overflow) |

## Type-Specific Behavior

### Arbitrary Precision Types (Suflae)

```suflae
# Integer: No overflow, exact arithmetic
let big = 999999999999999999999999 ** 42  # No problem!
let ratio = 22 / 7  # Returns exact Fraction, not decimal approximation

# Decimal: Arbitrary precision decimal arithmetic
let precise = 0.1 + 0.2  # Exactly 0.3, no floating point errors

# Fraction: Exact rational arithmetic
let third = 1 / 3        # Exact 1/3, not 0.333...
let result = third * 9   # Exactly 3, not 2.999...
```

### Fixed-Width Integer Types (RazorForge)

```razorforge
# Default behavior (crashing on overflow)
let a: s32 = 2_000_000_000
let b: s32 = 2_000_000_000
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
# Binary floating point (f16, f32, f64, f128)
let x: f64 = 3.14159
let y: f64 = 2.71828
let result = x * y + 1.0  # Standard IEEE 754 arithmetic

# Decimal floating point (d32, d64, d128)
let price: d64 = 19.99
let tax: d64 = 0.08
let total = price * (1.0 + tax)  # Exact decimal arithmetic, no binary rounding
```

### System Types

```razorforge
# System types always use wrapping arithmetic
let addr: uaddr = 0xFFFF_FFFF_FFFF_FFFF
let next = addr +% 1  # Wraps to 0x0000_0000_0000_0000

# Only wrapping variants are available for sys types
let offset: saddr = -1000
let adjusted = addr +% offset  # uaddr dominates type coercion
```

## Division Operations

### True Division (`/`)

Division behavior depends on the numeric type:

#### For `Integer` Type (Arbitrary Precision)

The `/` operator **IS supported** and returns `Fraction`:

```razorforge
# Integer division returns Fraction (Suflae only)
let a: Integer = 5
let b: Integer = 2
let result = a / b  # Fraction(5/2) - exact rational result

# Division by zero throws DivideByZeroError
let error = a / 0  # Throws DivideByZeroError at runtime
```

#### For Native Integer Types (RazorForge)

The `/` operator is a **compile error** - must use `//` instead:

```razorforge
# Native integer types - / is NOT supported
let x: s32 = 7
let y: s32 = 3

# ❌ COMPILE ERROR - / not supported for native integers
# let result = x / y  # ERROR: Use // for integer division

# ✅ CORRECT - Use // for floor division
let quotient = x // y  # 2 (floor division)
```

#### For Floating Point Types

The `/` operator performs exact division:

```razorforge
# Binary floating point division (f16, f32, f64, f128)
let x: f64 = 7.0
let y: f64 = 3.0
let quotient = x / y  # 2.333... (IEEE 754 double)

# Floating point division by zero produces infinity/NaN
let inf = 1.0 / 0.0    # +Infinity
let neg_inf = -1.0 / 0.0  # -Infinity
let nan = 0.0 / 0.0    # NaN
```

#### For Decimal Type

The `/` operator performs exact decimal division:

```razorforge
# Decimal division (d32, d64, d128)
let price: d64 = 19.99
let count: d64 = 3.0
let each = price / count  # Exact decimal result
```

### Summary of `/` Operator Support

| Type Category                                                         | `/` Support | Returns           | Notes                                 |
|-----------------------------------------------------------------------|-------------|-------------------|---------------------------------------|
| `Integer` (arbitrary precision, Suflae)                               | ✅ Yes       | `Fraction`        | Exact rational result                 |
| Native integers (`s8`, `s16`, `s32`, `s64`, `s128`, `u8`,..., `u128`) | ❌ No        | Compile Error     | Must use `//` instead                 |
| Floating point (`f16`, `f32`, `f64`, `f128`)                          | ✅ Yes       | Same float type   | IEEE 754 division                     |
| Decimal (`d32`, `d64`, `d128`)                                        | ✅ Yes       | Same decimal type | Exact decimal division                |
| `Fraction` (Suflae)                                                   | ✅ Yes       | `Fraction`        | Exact rational division               |
| System types (`uaddr`, `saddr`)                                       | ❌ No        | Compile Error     | Must use `//` with wrapping semantics |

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
let big: s32 = S32_MAX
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

# Division by zero throws DivideByZeroError
let error = 7 % 0    # Throws DivideByZeroError at runtime

# Checked remainder with zero detection
let safe_rem = 7 %? 0  # None (checked remainder by zero)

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

Fixed-width numeric types require exact matching—no automatic promotions between different bit widths or type families:

```razorforge
# Same types work fine
let a: s32 = 100
let b: s32 = 200
let result = a + b  # s32 (same type)

# Different bit widths require explicit conversion
let x: s8 = 100
let y: s32 = 200
# let error = x + y    # Compile error: s8 and s32 are incompatible
let correct = s32(x) + y  # OK: explicit conversion

# Different type families require explicit conversion
let u: u32 = 100
let s: s32 = 200
# let error = u + s    # Compile error: u32 and s32 are incompatible
let correct = s32!(u) + s  # OK: explicit conversion (check range first!)
```

### Arbitrary Precision Type Promotions (Suflae Only)

Only Suflae's arbitrary precision types (`Integer`, `Fraction`, `Decimal`) support implicit promotions:

```suflae
# Integer promotes to Fraction
let i: Integer = 5
let f: Fraction = 1/3
let result = i + f  # Fraction (Integer promoted to Fraction)

# Integer and Fraction promote to Decimal
let i: Integer = 42
let d: Decimal = 3.14
let mixed = i + d   # Decimal (Integer promoted to Decimal)

let f: Fraction = 1/2
let d: Decimal = 0.5
let exact = f + d   # Decimal (Fraction promoted to Decimal)
```

### System Type Dominance (RazorForge Only)

System types (`uaddr`, `saddr`) dominate all other numeric types in RazorForge:

```razorforge
# System types win in mixed operations
let x: u64 = 1000
let y: uaddr = 2000
let addr = x + y    # uaddr (system type dominates)

let a: s32 = 42
let b: saddr = -100
let offset = a + b  # saddr (system type dominates)
```

### Floating Point Type Matching

Binary and decimal floating point types also require exact matching:

```razorforge
# Same precision works
let a: f32 = 3.14
let b: f32 = 2.71
let result = a * b  # f32

# Different precisions require explicit conversion
let c: f32 = 3.14
let d: f64 = 2.71
# let error = c * d    # Compile error: f32 and f64 are incompatible
let correct = f64(c) * d  # OK: explicit conversion

# Binary and decimal floats never mix implicitly
let binary: f64 = 1.1
let decimal: d64 = 2.2
# let error = binary + decimal  # Compile error: different float families
let corrected = d64(binary) + decimal  # OK: explicit conversion
```

### Conversion Guidelines

```razorforge
# Use explicit conversions for clarity and safety
routine convert_safely(value: s8) -> s32 {
    return s32(value)  # Sign extension is safe
}

routine convert_with_check!(value: s64) -> s32 {
    if s64(S32_MIN) <= value <= s64(S32_MAX) {
        return s32(value)
    } else {
        absent
    }
}

# System types accept implicit conversions from other types
let normal: u32 = 1000
let sys: uaddr = normal  # OK: implicit conversion to system type
```

## Advanced Examples

### Safe Arithmetic Patterns

```razorforge
routine safe_multiply(a: s32, b: s32) -> Maybe<s32> {
    return a *? b
}

routine saturating_add_list(arr: List<u8>) -> u8 {
    let sum: u8 = 0
    for value in arr {
        sum = sum +^ value  # Never overflows, clamps to 255
    }
    return sum
}
```

### Performance-Critical Code

```razorforge
# Use wrapping arithmetic for performance when overflow is acceptable
routine hash_combine(a: uaddr, b: uaddr) -> uaddr {
    # Wrapping operations are often faster (no overflow checks)
    return a +% (b *% 0x9e3779b9)  # Golden ratio hash mixing
}

# Use system types for pointer arithmetic
routine array_offset(base: uaddr, index: uaddr, size: uaddr) -> uaddr {
    return base +% (index *% size)  # Address calculation
}
```

### Financial Calculations

```suflae
# Use decimal types for exact financial arithmetic
routine calculate_tax(price: Decimal, rate: Decimal) -> Decimal:
    return price * rate

routine compound_interest(principal: Decimal, rate: Decimal, years: Integer) -> Decimal:
    return principal * (1 + rate) ** years  # Exact calculation
```

## Important Notes

1. **Default Overflow Behavior**: Most integer operations panic on overflow for safety
2. **Euclidean Division**: Unlike C/Python, `//` and `%` use Euclidean division
3. **System Type Dominance**: `uaddr` and `saddr` always dominate type coercion
4. **No Implicit Conversions**: Binary and decimal floats require explicit conversion
5. **Division Operator Behavior**:
    - For `Integer` (arbitrary precision): `/` returns `Fraction` (exact rational result)
    - For native integers (`s8`, `s16`, etc.): `/` is a compile error, must use `//`
    - For floating point (`f32`, `f64`, etc.): `/` performs exact division
    - For `Decimal`: `/` performs exact decimal division
6. **Performance Variants**: Use `%` suffix for maximum performance when overflow is acceptable

## See Also

- [Numeric Types](https://github.com/dj-lumiere/razorforge-lang/wiki/Numeric-Types)—Detailed information about
  the numeric
  type system
- [Comparison Operators](https://github.com/dj-lumiere/razorforge-lang/wiki/Comparison-Operators)—Comparison and
  chaining operations
- [Type System](https://github.com/dj-lumiere/razorforge-lang/wiki/Type-System)—General type system and conversion
  rules
