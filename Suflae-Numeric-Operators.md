# Numeric Operators in Suflae

## Overview

Suflae provides comprehensive numeric operators for arbitrary precision types. The default types (`Integer`, `Decimal`,
`Fraction`) never overflow and provide exact arithmetic.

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

## Type-Specific Behavior

### Arbitrary Precision Types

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

### Basic Examples

```suflae
let count = 42           # Integer (arbitrary precision)
let price = 19.99        # Decimal (arbitrary precision)
let ratio = 1 / 3        # Fraction (exact 1/3)
let big = 999999999999999999999999  # No overflow!
```

## Division Operations

### True Division (`/`)

For `Integer` type, `/` returns `Fraction`:

```suflae
# Integer division returns Fraction
let a: Integer = 5
let b: Integer = 2
let result = a / b  # Fraction(5/2) - exact rational result

# Division by zero throws DivideByZeroError
let error = a / 0  # Throws DivideByZeroError at runtime
```

For `Decimal` type, `/` performs exact division:

```suflae
let price: Decimal = 19.99
let count: Decimal = 3.0
let each = price / count  # Exact decimal result
```

### Summary of `/` Operator Support

| Type Category | `/` Support | Returns    | Notes                   |
|---------------|-------------|------------|-------------------------|
| `Integer`     | Yes         | `Fraction` | Exact rational result   |
| `Decimal`     | Yes         | `Decimal`  | Exact decimal division  |
| `Fraction`    | Yes         | `Fraction` | Exact rational division |

### Floor Division (`//`)

Returns the quotient using Euclidean division:

```suflae
# Positive numbers
let quot1 = 7 // 3    # 2

# Mixed signs (Euclidean division)
let quot2 = -7 // 3   # -3 (not -2 like Python)
let quot3 = 7 // -3   # -2
let quot4 = -7 // -3  # 2

# Division by zero throws DivideByZeroError
let error = 7 // 0    # Throws DivideByZeroError at runtime
```

### Remainder (`%`)

Returns the Euclidean remainder (always non-negative):

```suflae
# Positive dividend
let rem1 = 7 % 3     # 1
let rem2 = 8 % 3     # 2

# Negative dividend (Euclidean remainder)
let rem3 = -7 % 3    # 2 (not -1 like Python)
let rem4 = -8 % 3    # 1 (not -2 like Python)

# The invariant: a == (a // b) * b + (a % b)
# And remainder is always: 0 <= (a % b) < |b|
```

## Operator Precedence

From highest to lowest precedence:

1. `**` (Power)—Right associative
2. Unary `+`, `-` (Sign)
3. `*`, `/`, `//`, `%` (Multiplicative) - Left associative
4. `+`, `-` (Additive)—Left associative

```suflae
# Examples of precedence
let result1 = 2 + 3 * 4      # 14 (not 20)
let result2 = 2 ** 3 ** 2    # 512 (2^(3^2), not (2^3)^2)
let result3 = -2 ** 2        # -4 (-(2^2), not (-2)^2)
```

## Type Promotions

Suflae's arbitrary precision types support implicit promotions:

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

## Examples

### Financial Calculations

```suflae
# Use decimal types for exact financial arithmetic
routine calculate_tax(price: Decimal, rate: Decimal) -> Decimal:
    return price * rate

routine compound_interest(principal: Decimal, rate: Decimal, years: Integer) -> Decimal:
    return principal * (1 + rate) ** years  # Exact calculation
```

### Mathematical Operations

```suflae
routine factorial(n: Integer) -> Integer:
    if n <= 1:
        return 1
    return n * factorial(n - 1)

# No overflow - works for any size!
let big_factorial = factorial(100)  # Exact result

# Exact fractions
routine harmonic_sum(n: Integer) -> Fraction:
    var sum: Fraction = 0
    for i in 1 to n:
        sum = sum + 1 / i
    return sum  # Exact rational result
```

## Using Fixed-Width Types

For performance-critical code, you can import fixed-width types:

```suflae
import std/fixed_width_numeral/{S32, F64, D128}

routine performance():
    let x: S32 = 42      # 32-bit integer
    let y: F64 = 3.14    # 64-bit binary float
    let z: D128 = 0.1    # 128-bit decimal float (exact 0.1)
```

## Important Notes

1. **No Overflow**: Arbitrary precision types never overflow
2. **Exact Arithmetic**: `Integer` and `Fraction` provide exact results
3. **Euclidean Division**: `//` and `%` use Euclidean division (remainder always non-negative)
4. **Type Promotions**: Implicit promotions: Integer → Fraction → Decimal
5. **Division Returns Fraction**: `Integer / Integer` returns `Fraction`, not rounded integer

## See Also

- [Suflae Numeric Types](Suflae-Numeric-Types.md) - Numeric type system
- [Suflae Comparison Operators](Suflae-Comparison-Operators.md) - Comparison operations
- [RazorForge Numeric Operators](RazorForge-Numeric-Operators.md) - RazorForge version
