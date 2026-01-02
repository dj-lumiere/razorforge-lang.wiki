# Numeric Types in Suflae

## Default Types

Suflae provides arbitrary precision numeric types by default:

- **Integer**: Arbitrary precision integer (default for whole numbers)
- **Decimal**: Arbitrary precision decimal (default for decimals)
- **Fraction**: Exact rational numbers (result of Integer division)

```suflae
let count = 42           # Integer (arbitrary precision)
let price = 19.99        # Decimal (arbitrary precision)
let ratio = 1 / 3        # Fraction (exact 1/3, not 0.333...)
let big = 999999999999999999999999  # No overflow!
```

## Implicit View for Arithmetic Operators

`Integer`, `Decimal`, and `Fraction` are **entity types**, meaning they follow entity memory semantics. However, *
*arithmetic operators have special implicit viewing**:

```suflae
let a: Integer = 100
let b: Integer = 200
let c = a + b  # ✅ Compiler implicitly inserts .view() for operators
```

This applies to:

- **Arithmetic**: `+`, `-`, `*`, `/`, `//`, `%`, `**`
- **Comparison**: `==`, `!=`, `<`, `>`, `<=`, `>=`
- **Bitwise** (Integer only): `&`, `|`, `^`, `<<`, `>>`

## Division Operations

### True Division (`/`)

Returns exact `Fraction` for Integer division:

```suflae
let a: Integer = 5
let b: Integer = 2
let result = a / b  # Fraction(5/2), not 2.5 or 2
```

### Integer Division (`//`)

Returns Euclidean quotient:

```suflae
let a = 7
let b = 3
let quot = a // b  # 2 (Euclidean quotient)
```

### Remainder (`%`)

Returns Euclidean remainder (always non-negative):

```suflae
let a = -7
let b = 3
let rem = a % b  # 2 (Euclidean remainder, always non-negative)
```

## Numeric Literals

```suflae
42          # Decimal integer
0x2A        # Hexadecimal
0o52        # Octal
0b101010    # Binary
3.14        # Decimal float
3.14e10     # Scientific notation
1_000_000   # Underscores for readability
```

## Fixed-Width Types (via import)

For performance-critical code, fixed-width types are available with explicit import:

```suflae
import std/fixed_width_numeral/{S32, F64, D128}

routine performance():
    let x: S32 = 42      # 32-bit integer
    let y: F64 = 3.14    # 64-bit binary float
    let z: D128 = 0.1    # 128-bit decimal float (exact 0.1)
```

You can use all of `s`, `u`, `f`, `d` types, plus `SAddr`, `UAddr`.

## Type Promotions

Suflae's arbitrary precision types support implicit promotions:

```suflae
# Integer promotes to Fraction
let i: Integer = 5
let f: Fraction = 1/3
let result = i + f  # Fraction

# Integer and Fraction promote to Decimal
let i: Integer = 42
let d: Decimal = 3.14
let mixed = i + d   # Decimal

let f: Fraction = 1/2
let d: Decimal = 0.5
let exact = f + d   # Decimal
```

## Examples

### Arbitrary Precision Arithmetic

```suflae
# No overflow ever!
let factorial_100 = 1
for i in 1 to 101:  # 1, 2, ..., 100 (exclusive upper bound)
    factorial_100 = factorial_100 * i
# Result: exact 158-digit number

# Exact fractions
let third = 1 / 3
let result = third * 3  # Exactly 1, not 0.999...

# Arbitrary precision decimals
let precise = 0.1 + 0.2  # Exactly 0.3
```

### Financial Calculations

```suflae
routine calculate_compound_interest(principal: Decimal, rate: Decimal, years: Integer) -> Decimal:
    return principal * (1 + rate) ** years  # Exact calculation

let investment = 10000.00
let annual_rate = 0.05
let final_value = calculate_compound_interest(investment, annual_rate, 30)
```

## Comparison with RazorForge

| Feature       | Suflae                | RazorForge          |
|---------------|-----------------------|---------------------|
| Default int   | `Integer` (arbitrary) | `S32` (32-bit)      |
| Default float | `Decimal` (arbitrary) | `F64` (64-bit)      |
| Overflow      | Never                 | Crash/wrap/saturate |
| Division      | Returns `Fraction`    | Compile error       |
| Fixed-width   | Via import            | Built-in            |

## See Also

- [Suflae Operators](Suflae-Operators.md) - Arithmetic operations
- [Suflae Core](Suflae-Core.md) - Core type system
- [RazorForge Numeric Types](RazorForge-Numeric-Types.md) - RazorForge version
