# Numeric Types in RazorForge

## Type Categories

### Signed Fixed-Width Integer Types

| Type | Size     | Range             |
|------|----------|-------------------|
| S8   | 8 bits   | -128 to 127       |
| S16  | 16 bits  | -32,768 to 32,767 |
| S32  | 32 bits  | -2^31 to 2^31-1   |
| S64  | 64 bits  | -2^63 to 2^63-1   |
| S128 | 128 bits | -2^127 to 2^127-1 |

### Unsigned Fixed-Width Integer Types

| Type | Size     | Range        |
|------|----------|--------------|
| U8   | 8 bits   | 0 to 255     |
| U16  | 16 bits  | 0 to 65,535  |
| U32  | 32 bits  | 0 to 2^32-1  |
| U64  | 64 bits  | 0 to 2^64-1  |
| U128 | 128 bits | 0 to 2^128-1 |

### Binary Floating Point Types (IEEE 754 Binary)

| Type | Size     | Precision           |
|------|----------|---------------------|
| F16  | 16 bits  | Half precision      |
| F32  | 32 bits  | Single precision    |
| F64  | 64 bits  | Double precision    |
| F128 | 128 bits | Quadruple precision |

### Decimal Floating Point Types (IEEE 754 Decimal)

Using Intel's libdfp for implementation. It is in **Binary Integer Decimal** mode.

| Type | Size     | Use Case                |
|------|----------|-------------------------|
| D32  | 32 bits  | Financial calculations  |
| D64  | 64 bits  | Scientific calculations |
| D128 | 128 bits | High-precision math     |

### System-Dependent Integer Types

Platform-native integer types that match the architecture's word size.

| Type  | Size               | Range                                                                                                      | Usage                              |
|-------|--------------------|------------------------------------------------------------------------------------------------------------|------------------------------------|
| SAddr | Platform-dependent | 64-bit: -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807<br>32-bit: -2,147,483,648 to 2,147,483,647 | Memory offsets, pointer arithmetic |
| UAddr | Platform-dependent | 64-bit: 0 to 18,446,744,073,709,551,615<br>32-bit: 0 to 4,294,967,295                                      | Memory addresses, sizes, indices   |

#### Special Semantics

Unlike regular integer types, `SAddr` and `UAddr` have unique behaviors:

- **Always wrapping arithmetic**—No overflow checking
- **Implicit conversions**—Can implicitly convert from/to other numeric types
- **Hexadecimal display**—Always print as hex (e.g., `0xDEADBEEF`)
- **Type coercion dominance**—In mixed arithmetic, the result is always sys type

```razorforge
# Example behaviors
let addr: UAddr = 0xFFFF_FFFF_FFFF_FFFF
let next = addr +% 1 # Wraps to 0, no panic

# Type coercion
let x: U32 = 100
let y: UAddr = x  # Implicit conversion
let z = x +% y  # Result is UAddr

# Display
show(addr)  # Prints: "0xFFFF_FFFF_FFFF_FFFF"
```

## Division Operations

### True Division (`/`)

Supported for: `f` types, `d` types (NOT for native integers)

```razorforge
# Float division
let x: F64 = 7.0
let y: F64 = 3.0
let result = x / y  # 2.333...

# Integer division - use //
let a: S32 = 7
let b: S32 = 3
let quot = a // b  # 2 (floor division)
```

### Integer Division (`//`)

Supported for: `s` types, `u` types (Euclidean quotient)

```razorforge
let a = 7
let b = 3
let quot = a // b  # 2 (Euclidean quotient)
```

### Remainder (`%`)

Supported for: `s` types, `u` types (Euclidean remainder)

```razorforge
let a = -7
let b = 3
let rem = a % b  # 2 (Euclidean remainder, always non-negative)
```

## Numeric Literals

```razorforge
42          # Decimal integer
0x2A        # Hexadecimal
0o52        # Octal
0b101010    # Binary
3.14        # Decimal float
3.14e10     # Scientific notation
1_000_000   # Underscores for readability

# Type suffixes
42s32       # S32 literal
100u64      # U64 literal
3.14f32     # F32 literal
19.99d64    # D64 literal
```

## Examples

### Type Declarations

```razorforge
let small: U8 = 255
let counter: S32 = -1000
let big: S128 = 170141183460469231731687303715884105727

let pi: F64 = 3.14159265358979323846
let price: D64 = 19.99  # Exact decimal, no binary rounding
```

### Overflow Handling

```razorforge
let max: S32 = S32_MAX
let overflow = max + 1      # Crashes
let wrapped = max +% 1      # Wraps to S32_MIN
let saturated = max +^ 1    # Stays at S32_MAX
let checked = max +? 1      # Returns None
```

## See Also

- [RazorForge Numeric Operators](RazorForge-Numeric-Operators.md) - Arithmetic operations
- [RazorForge Core](RazorForge-Core.md) - Core type system
- [Suflae Numeric Types](Suflae-Numeric-Types.md) - Suflae version
