# Numeric Types

## Type Categories

### IEEE 754 Floating Point Types

- **Binary floating point** (`f` types): f16, f32, f64, f128
- **Decimal floating point** (`d` types): d32, d64, d128

The `d` types use IEEE 754 decimal representation, avoiding binary rounding errors for decimal values.

## Suflae Numeric Types

### Default Types

- **Integer**: Arbitrary precision integer (default for whole numbers)
- **Decimal**: Arbitrary precision decimal (default for decimals)
- **Fraction**: Exact rational numbers (result of Integer division)

```suflae
let count = 42           # Integer (arbitrary precision)
let price = 19.99        # Decimal (arbitrary precision)
let ratio = 1 / 3        # Fraction (exact 1/3, not 0.333...)
let big = 999999999999999999999999  # No overflow!
```

### Implicit View for Arithmetic Operators

`Integer`, `Decimal`, and `Fraction` are **entity types**, meaning they follow entity memory semantics (require
`.view()`, `.retain()`, etc. for assignment). However, **arithmetic operators have special implicit viewing**:

```razorforge
let a: Integer = 100
let b: Integer = 200
let c = a + b  # ✅ Compiler implicitly inserts .view() for operators
```

```suflae
let a: Integer = 100
let b: Integer = 200
let c = a + b  # ✅ Compiler implicitly inserts .view() for operators
```

**Assignment still requires explicit handling:**

```razorforge
let a: Integer = 100
let b = a           # ❌ CE: Must use .view()/.retain()/.consume()
let b = a.retain()  # ✅ RC copy
let b = a.view()    # ✅ Read-only access
```

**Why this design?**

- **Operators feel natural**: Math expressions work without explicit `.view()` calls
- **Assignment remains explicit**: Copying large numbers requires intentional `.retain()`
- **Performance clarity**: Assignment semantics are clear (retain vs view vs consume)

This applies to:

- **Arithmetic**: `+`, `-`, `*`, `/`, `//`, `%`, `**`
- **Comparison**: `==`, `!=`, `<`, `>`, `<=`, `>=`
- **Bitwise** (Integer only): `&`, `|`, `^`, `<<`, `>>`

### Fixed-Width Types (via import)

In Suflae, fixed-width types are available with explicit import:
You can use `s32`, `s64`, `s128`, `u32`, `u64`, `u128`, `f32`, `f64`, `d128`.

```suflae
import std/fixed_width_numeral/{s32, f64, d128}

routine performance():
    let x: s32 = 42      # 32-bit integer
    let y: f64 = 3.14    # 64-bit binary float
    let z: d128 = 0.1    # 128-bit decimal float (exact 0.1)
```

## RazorForge Numeric Types

### Signed Fixed-Width Integer Types

| Type | Size     | Range             |
|------|----------|-------------------|
| s8   | 8 bits   | -128 to 127       |
| s16  | 16 bits  | -32,768 to 32,767 |
| s32  | 32 bits  | -2^31 to 2^31-1   |
| s64  | 64 bits  | -2^63 to 2^63-1   |
| s128 | 128 bits | -2^127 to 2^127-1 |

### Unsigned Fixed-Width Integer Types

| Type | Size     | Range        |
|------|----------|--------------|
| u8   | 8 bits   | 0 to 255     |
| u16  | 16 bits  | 0 to 65,535  |
| u32  | 32 bits  | 0 to 2^32-1  |
| u64  | 64 bits  | 0 to 2^64-1  |
| u128 | 128 bits | 0 to 2^128-1 |

### Binary Floating Point Types (IEEE 754 Binary)

| Type | Size     | Precision           |
|------|----------|---------------------|
| f16  | 16 bits  | Half precision      |
| f32  | 32 bits  | Single precision    |
| f64  | 64 bits  | Double precision    |
| f128 | 128 bits | Quadruple precision |

### Decimal Floating Point Types (IEEE 754 Decimal)

Using Intel's libdfp for implementation. It is in **Binary Integer Decimal** mode.
[More info](https://en.wikipedia.org/wiki/Decimal128_floating-point_format#BID_Binary_Integer_Decimal_significand_field)

| Type | Size     | Use Case                |
|------|----------|-------------------------|
| d32  | 32 bits  | Financial calculations  |
| d64  | 64 bits  | Scientific calculations |
| d128 | 128 bits | High-precision math     |

### System-Dependent Integer Types

Platform-native integer types that match the architecture's word size. Used for memory addresses, offsets, and low-level
operations.

| Type  | Size               | Range                                                                                                      | Usage                              |
|-------|--------------------|------------------------------------------------------------------------------------------------------------|------------------------------------|
| saddr | Platform-dependent | 64-bit: -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807<br>32-bit: -2,147,483,648 to 2,147,483,647 | Memory offsets, pointer arithmetic |
| uaddr | Platform-dependent | 64-bit: 0 to 18,446,744,073,709,551,615<br>32-bit: 0 to 4,294,967,295                                      | Memory addresses, sizes, indices   |

#### Special Semantics

Unlike regular integer types, `saddr` and `uaddr` have unique behaviors:

- **Always wrapping arithmetic**—No overflow checking
- **Implicit conversions**—Can implicitly convert from/to other numeric types
- **Hexadecimal display**—Always print as hex (e.g., `0xDEADBEEF`)
- **Type coercion dominance**—In mixed arithmetic, the result is always sys type (uaddr and saddr cannot be mixed)

```razorforge
# Example behaviors
let addr: uaddr = 0xFFFF_FFFF_FFFF_FFFF
let next = addr +% 1 # Wraps to 0, no panic

# Type coercion
let x: u32 = 100
let y: uaddr = x  # Implicit conversion
let z = x +% y  # Result is uaddr

# Display
show(addr)  # Prints: "0xFFFF_FFFF_FFFF_FFFF"
```

Note: These types are intended for low-level system programming. Use regular integer types (`s32`, `u64`, etc.) for
normal arithmetic operations.

## Division Operations

### True Division (`/`)

Supported for: `Integer`, `Fraction`, `Decimal`, `f` types, `d` types

```razorforge
let a: Integer = 5
let b: Integer = 2
let result = a / b  # Result is Fraction(5/2), not 2.5 or 2
```

### Integer Division (`//`)

Supported for: `Integer`, `s` types, `u` types (Euclidean quotient)

```razorforge
let a = 7
let b = 3
let quot = a // b  # 2 (Euclidean quotient)
```

### Remainder (`%`)

Supported for: `Integer`, `s` types, `u` types (Euclidean remainder)

```razorforge
let a = -7
let b = 3
let rem = a % b  # 2 (Euclidean remainder, always non-negative)
```

## Numeric Literals

Both languages support:

```
42          # Decimal integer
0x2A        # Hexadecimal
0o52        # Octal
0b101010    # Binary
3.14        # Decimal float
3.14e10     # Scientific notation
1_000_000   # Underscores for readability
```

## System Types

`saddr` and `uaddr` have special semantics:

- Always wrapping arithmetic
- Implicit conversions
- Display as hex
- "Black hole" in type coercion—always win

These are for addresses and system values, not mathematical operations.
