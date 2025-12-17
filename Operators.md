# Operators

## Overview

RazorForge and Suflae share the same operators with identical semantics. Operators can be overloaded by implementing the
corresponding dunder methods (`__add__`, `__eq__`, etc.).

---

## Arithmetic Operators

### Standard Arithmetic

| Operator | Name           | Method         | Example  | Applicable To                                            |
|----------|----------------|----------------|----------|----------------------------------------------------------|
| `+`      | Addition       | `__add__`      | `a + b`  | `sN`, `uN`, `fN`, `dN`, `Integer`, `Fraction`, `Decimal` |
| `-`      | Subtraction    | `__sub__`      | `a - b`  | `sN`, `uN`, `fN`, `dN`, `Integer`, `Fraction`, `Decimal` |
| `*`      | Multiplication | `__mul__`      | `a * b`  | `sN`, `uN`, `fN`, `dN`, `Integer`, `Fraction`, `Decimal` |
| `/`      | Division       | `__truediv__`  | `a / b`  | `fN`, `dN`, `Integer`, `Fraction`, `Decimal`             |
| `//`     | Floor Division | `__floordiv__` | `a // b` | `sN`, `uN`, `Integer`                                    |
| `%`      | Remainder      | `__mod__`      | `a % b`  | `sN`, `uN`, `Integer`                                    |
| `**`     | Power          | `__pow__`      | `a ** b` | `sN`, `uN`, `fN`, `dN`, `Integer`, `Fraction`, `Decimal` |
| `-`      | Negation       | `__neg__`      | `-a`     | `sN`, `fN`, `dN`, `Integer`, `Fraction`, `Decimal`       |

**Note:** Standard arithmetic on integers can crash on overflow or division by zero. Use variant arithmetic for explicit
error handling.

### Wrapping Arithmetic (`+%`, `-%`, `*%`, `**%`)

Wrapping arithmetic wraps around on overflow (modular arithmetic):

| Operator | Name              | Method         | Example   | Applicable To |
|----------|-------------------|----------------|-----------|---------------|
| `+%`     | Wrapping Add      | `__add_wrap__` | `a +% b`  | `sN`, `uN`    |
| `-%`     | Wrapping Subtract | `__sub_wrap__` | `a -% b`  | `sN`, `uN`    |
| `*%`     | Wrapping Multiply | `__mul_wrap__` | `a *% b`  | `sN`, `uN`    |
| `**%`    | Wrapping Power    | `__pow_wrap__` | `a **% b` | `sN`, `uN`    |

```razorforge
let a: u8 = 250
let b: u8 = 10
let result = a +% b  # 4 (wraps around: 260 % 256)
```

### Saturating Arithmetic (`+^`, `-^`, `*^`, `**^`)

Saturating arithmetic clamps to min/max on overflow:

| Operator | Name                | Method        | Example   | Applicable To |
|----------|---------------------|---------------|-----------|---------------|
| `+^`     | Saturating Add      | `__add_sat__` | `a +^ b`  | `sN`, `uN`    |
| `-^`     | Saturating Subtract | `__sub_sat__` | `a -^ b`  | `sN`, `uN`    |
| `*^`     | Saturating Multiply | `__mul_sat__` | `a *^ b`  | `sN`, `uN`    |
| `**^`    | Saturating Power    | `__pow_sat__` | `a **^ b` | `sN`, `uN`    |

```razorforge
let a: u8 = 250
let b: u8 = 10
let result = a +^ b  # 255 (clamped to max)
```

### Checked Arithmetic (`+?`, `-?`, `*?`, `//?`, `%?`, `**?`)

Checked arithmetic returns `Maybe<T>`:

| Operator | Name                   | Method                 | Example   | Applicable To |
|----------|------------------------|------------------------|-----------|---------------|
| `+?`     | Checked Add            | `__add_checked__`      | `a +? b`  | `sN`, `uN`    |
| `-?`     | Checked Subtract       | `__sub_checked__`      | `a -? b`  | `sN`, `uN`    |
| `*?`     | Checked Multiply       | `__mul_checked__`      | `a *? b`  | `sN`, `uN`    |
| `//?`    | Checked Floor Division | `__floordiv_checked__` | `a //? b` | `sN`, `uN`    |
| `%?`     | Checked Remainder      | `__mod_checked__`      | `a %? b`  | `sN`, `uN`    |
| `**?`    | Checked Power          | `__pow_checked__`      | `a **? b` | `sN`, `uN`    |

```razorforge
let a: s32 = S32_MAX
let b: s32 = 1
let result = a +? b  # None (overflow detected)

when result {
    is None => show("Overflow!")
    else value => show(f"Result: {value}")
}

# Division by zero returns None
let div_result = 10 //? 0  # None
```

---

## Text Operators

Text types support concatenation and repetition operators:

| Operator | Name          | Method    | Example         | Description                 |
|----------|---------------|-----------|-----------------|-----------------------------|
| `+`      | Concatenation | `__add__` | `text1 + text2` | Concatenate two text values |
| `*`      | Repetition    | `__mul__` | `text * count`  | Repeat text count times     |

### Text Concatenation

```razorforge
let greeting = "Hello, " + "World!"  # "Hello, World!"
let path = "/home/" + username + "/documents"

# Works with Text<Letter> types
let msg: Text<letter32> = base_msg + suffix
```

### Text Repetition

```razorforge
let separator = "-" * 40  # "----------------------------------------"
let indent = " " * 4      # "    "
let banner = "=" * 80

# count must be Integral type
let repeated: Text = "abc" * 5  # "abcabcabcabcabc"
```

**Note:** Only `Text * Integral` is supported (not `Integral * Text`). Implement `Integral.__mul__(you: Text)` if you
need the reverse order.

**Alternative:** For more explicit code, use the `.repeat(count)` method:

```razorforge
let separator = "-".repeat(40)
```

---

## Comparison Operators

### Equality (Overloadable)

| Operator | Name      | Method   | Example  |
|----------|-----------|----------|----------|
| `==`     | Equal     | `__eq__` | `a == b` |
| `!=`     | Not Equal | `__ne__` | `a != b` |

Equality operators can be overloaded for custom equality semantics. If you implement `__eq__`, the compiler
automatically generates `__ne__`.

**Available for:** records, residents, entities, choices  
**NOT available for:** variants

### Identity (Non-overloadable)

| Operator | Name          | Example   | Applicable To   |
|----------|---------------|-----------|-----------------|
| `===`    | Identical     | `a === b` | Entity/Resident |
| `!==`    | Not Identical | `a !== b` | Entity/Resident |

Identity operators are **non-overloadable** - they always check if two references point to the same instance.

### Ordering (Overloadable)

| Operator | Name                  | Method   | Example  |
|----------|-----------------------|----------|----------|
| `<`      | Less Than             | `__lt__` | `a < b`  |
| `<=`     | Less Than or Equal    | `__le__` | `a <= b` |
| `>`      | Greater Than          | `__gt__` | `a > b`  |
| `>=`     | Greater Than or Equal | `__ge__` | `a >= b` |

Ordering operators can be overloaded for custom sorting and comparison logic.

### Equality vs Identity

```razorforge
let a = User(name: "Alice")
let b = User(name: "Alice")

a == b   # true (same values - structural equality)
a === b  # false (different instances)
```

| Operator    | Checks              | Use Case                   |
|-------------|---------------------|----------------------------|
| `==`/`!=`   | Structural equality | Are the values the same?   |
| `===`/`!==` | Identity equality   | Is this the same instance? |

**Behavior by type:**

- **Entity**: `==` compares field values, `===` checks same instance
- **Record, Choice, Variant**: Only `==` is present
- **Resident**: `==` compares field values, `===` checks same instance

(`Resident` is RazorForge only)

**Note:** For custom equality logic, implement `__eq__` and `__ne__` dunder methods.

### Chained Comparisons

Comparisons can be chained:

```razorforge
if 0 <= index < length {
    # Valid index
}

if min <= value <= max {
    # In range
}
```

Look at the [Comparison Operators](https://github.com/dj-lumiere/razorforge-lang/wiki/Comparison-Operators) for more
info.

---

## Logical Operators

| Operator | Name        | Example   | Applicable To |
|----------|-------------|-----------|---------------|
| `and`    | Logical AND | `a and b` | bool          |
| `or`     | Logical OR  | `a or b`  | bool          |
| `not`    | Logical NOT | `not a`   | bool          |

**Note:** Use `and`, `or`, `not` keywords (not `&&`, `||`, `!`).

```razorforge
if condition1 and condition2 {
    # Both true
}

if condition1 or condition2 {
    # At least one true
}

if not condition {
    # Condition is false
}
```

### Short-Circuit Evaluation

`and` and `or` use short-circuit evaluation:

```razorforge
# b() is only called if a() returns true
if a() and b() { ... }

# b() is only called if a() returns false
if a() or b() { ... }
```

---

## Bitwise Operators

| Operator | Name        | Method    | Example  | Available On          |
|----------|-------------|-----------|----------|-----------------------|
| `&`      | Bitwise AND | `__and__` | `a & b`  | `sN`, `uN`, `Integer` |
| `\|`     | Bitwise OR  | `__or__`  | `a \| b` | `sN`, `uN`, `Integer` |
| `^`      | Bitwise XOR | `__xor__` | `a ^ b`  | `sN`, `uN`, `Integer` |
| `~`      | Bitwise NOT | `__not__` | `~a`     | `sN`, `uN`, `Integer` |

```razorforge
let flags: u32 = 0b1010
let mask: u32 = 0b1100

let result = flags & mask    # 0b1000
let combined = flags | mask  # 0b1110
let toggled = flags ^ mask   # 0b0110
let inverted = ~flags        # All bits flipped
```

### Shift Operators

| Operator | Name                | Method             | Available On          |
|----------|---------------------|--------------------|-----------------------|
| `<<`     | Left Shift          | `__ashl__`         | `sN`, `uN`, `Integer` |
| `<<?`    | Checked Left Shift  | `__ashl_checked__` | `sN`, `uN`, `Integer` |
| `>>`     | Right Shift         | `__ashr__`         | `sN`, `uN`, `Integer` |
| `<<<`    | Logical Left Shift  | `__lshl__`         | `sN`, `uN`            |
| `>>>`    | Logical Right Shift | `__lshr__`         | `sN`, `uN`            |

**Arithmetic shifts** (`<<`, `<<?`, `>>`):

- `<<` can crash on overflow for signed integers
- `<<?` returns `Maybe<T>` on overflow
- `>>` sign-extends for signed, zero-fills for unsigned

**Logical shifts** (`<<<`, `>>>`):

- Treat the value as raw bits, ignoring sign
- Only available on fixed-size integers (`sN`, `uN`)

**Availability by type:**

| Type      | `<<` | `<<?` | `>>` | `<<<` | `>>>` |
|-----------|------|-------|------|-------|-------|
| `sN`      | Yes  | Yes   | Yes  | Yes   | Yes   |
| `uN`      | Yes  | Yes   | Yes  | Yes   | Yes   |
| `Integer` | Yes  | No    | Yes  | No    | No    |

**Note:** For `uN`, `<<`/`<<<` and `>>`/`>>>` are identical since there's no sign to consider.

```razorforge
let x: s32 = -3  # 0xFFFFFFFD

# Arithmetic shifts (sign-aware)
x << 1   # -6 (sign preserved, can crash on overflow)
x <<? 1  # Maybe<s32> - None if overflow
x >> 1   # -2 (sign-extends)

# Logical shifts (raw bits)
x <<< 1  # 0xFFFFFFFA (just shifts bits, wraps)
x >>> 1  # 0x7FFFFFFE (zero-fills)

# For unsigned, << and <<< behave the same
let y: u32 = 0x80000000
y << 1   # 0x00000000
y <<< 1  # 0x00000000 (identical)
```

---

## Assignment Operators

### Simple Assignment

```razorforge
var x: s32 = 10
x = 20
```

### Compound Assignment

| Operator | Equivalent    |
|----------|---------------|
| `+=`     | `x = x + y`   |
| `-=`     | `x = x - y`   |
| `*=`     | `x = x * y`   |
| `/=`     | `x = x / y`   |
| `//=`    | `x = x // y`  |
| `%=`     | `x = x % y`   |
| `&=`     | `x = x & y`   |
| `\|=`    | `x = x \| y`  |
| `^=`     | `x = x ^ y`   |
| `<<=`    | `x = x << y`  |
| `>>=`    | `x = x >> y`  |
| `<<<=`   | `x = x <<< y` |
| `>>>=`   | `x = x >>> y` |

### Variant Compound Assignment

| Operator | Description                |
|----------|----------------------------|
| `+%=`    | Wrapping add assign        |
| `-%=`    | Wrapping subtract assign   |
| `*%=`    | Wrapping multiply assign   |
| `+^=`    | Saturating add assign      |
| `-^=`    | Saturating subtract assign |
| `*^=`    | Saturating multiply assign |

---

## Range Operators

| Syntax            | Description               | Example              |
|-------------------|---------------------------|----------------------|
| `a to b`          | Inclusive range [a, b]    | `0 to 10`            |
| `a to b by c`     | Inclusive range with step | `0 to 100 by 5`      |
| `a downto b`      | Reverse inclusive range   | `10 downto 0`        |
| `a downto b by c` | Reverse range with step   | `100 downto 0 by 10` |

```razorforge
# Iterate 0, 1, 2, ..., 10
for i in 0 to 10 {
    show(i)
}

# Iterate 0, 5, 10, ..., 100
for i in 0 to 100 by 5 {
    show(i)
}

# Iterate 10, 9, 8, ..., 0
for i in 10 downto 0 {
    show(i)
}
```

If you use `a to b`, b should not be smaller than a, and for `a downto b`, b should not be larger than a. It is
**enforced by compiler**.

---

## Type Operators

| Operator      | Name       | Description                        |
|---------------|------------|------------------------------------|
| `is`, `isnot` | Type Check | Check if value is of specific type |

### `is` Operator

Used in `when` patterns for type matching:

```razorforge
when value {
    is s32 n => show(f"Integer: {n}")
    is Text t => show(f"Text: {t}")
    else => show("Unknown")
}
```

---

## Access Operators

| Operator | Name          | Description                 |
|----------|---------------|-----------------------------|
| `.`      | Member Access | Access field or method      |
| `[]`     | Index Access  | Access element by index     |
| `()`     | Call          | Call routine or constructor |

```razorforge
# Member access
point.x
point.distance_to(you)

# Index access
array[0]
dict["key"]

# Call
calculate(10, 20)
Point(x: 5, y: 10)
```

---

## Optional Operators

| Operator | Name           | Description                          |
|----------|----------------|--------------------------------------|
| `?.`     | Optional Chain | Safe navigation through Maybe values |
| `??`     | Coalesce       | Provide default for None/Error       |

```razorforge
# Optional chaining
let name = user?.profile?.name

# Elvis operator (default value)
let value = maybe_value ?? default_value
```

---

## Operator Precedence

From highest to lowest precedence:

| Level | Operators                        | Associativity |
|-------|----------------------------------|---------------|
| 1     | `()`, `[]`, `.`                  | Left          |
| 2     | `-` (unary), `~`, `not`          | Right         |
| 3     | `*`, `/`, `//`, `%`              | Left          |
| 4     | `+`, `-`                         | Left          |
| 5     | `<<`, `>>`, `<<<`, `>>>`         | Left          |
| 6     | `&`                              | Left          |
| 7     | `^`                              | Left          |
| 8     | `\|`                             | Left          |
| 9     | `==`, `!=`, `<`, `<=`, `>`, `>=` | Left          |
| 10    | `and`                            | Left          |
| 11    | `or`                             | Left          |
| 12    | `??`                             | Right         |
| 13    | `=`, `+=`, `-=`, etc.            | Right         |

---

## Operator Overloading

Operators are implemented via dunder methods:

```razorforge
record Vector2 {
    x: f64
    y: f64
}

routine Vector2.__add__(you: Vector2) -> Vector2 {
    return Vector2(x: me.x + you.x, y: me.y + you.y)
}

routine Vector2.__sub__(you: Vector2) -> Vector2 {
    return Vector2(x: me.x - you.x, y: me.y - you.y)
}

routine Vector2.__mul__(scalar: f64) -> Vector2 {
    return Vector2(x: me.x * scalar, y: me.y * scalar)
}

routine Vector2.__neg__() -> Vector2 {
    return Vector2(x: -me.x, y: -me.y)
}

# Usage
let v1 = Vector2(x: 1.0, y: 2.0)
let v2 = Vector2(x: 3.0, y: 4.0)
let v3 = v1 + v2        # Vector2(x: 4.0, y: 6.0)
let v4 = v1 * 2.0       # Vector2(x: 2.0, y: 4.0)
let v5 = -v1            # Vector2(x: -1.0, y: -2.0)
```

### All Overloadable Operators

| Category   | Method                 | Operator    |
|------------|------------------------|-------------|
| Arithmetic | `__add__`              | `+`         |
|            | `__sub__`              | `-`         |
|            | `__mul__`              | `*`         |
|            | `__truediv__`          | `/`         |
|            | `__floordiv__`         | `//`        |
|            | `__mod__`              | `%`         |
|            | `__pow__`              | `**`        |
|            | `__neg__`              | `-` (unary) |
| Wrapping   | `__add_wrap__`         | `+%`        |
|            | `__sub_wrap__`         | `-%`        |
|            | `__mul_wrap__`         | `*%`        |
|            | `__floordiv_wrap__`    | `//%`       |
|            | `__mod_wrap__`         | `%%`        |
|            | `__pow_wrap__`         | `**%`       |
| Saturating | `__add_sat__`          | `+^`        |
|            | `__sub_sat__`          | `-^`        |
|            | `__mul_sat__`          | `*^`        |
|            | `__floordiv_sat__`     | `//^`       |
|            | `__mod_sat__`          | `%^`        |
|            | `__pow_sat__`          | `**^`       |
| Checked    | `__add_checked__`      | `+?`        |
|            | `__sub_checked__`      | `-?`        |
|            | `__mul_checked__`      | `*?`        |
|            | `__floordiv_checked__` | `//?`       |
|            | `__mod_checked__`      | `%?`        |
|            | `__pow_checked__`      | `**?`       |
| Equality   | `__eq__`               | `==`        |
|            | `__ne__`               | `!=`        |
| Ordering   | `__lt__`               | `<`         |
|            | `__le__`               | `<=`        |
|            | `__gt__`               | `>`         |
|            | `__ge__`               | `>=`        |
| Bitwise    | `__and__`              | `&`         |
|            | `__or__`               | `\|`        |
|            | `__xor__`              | `^`         |
|            | `__not__`              | `~`         |
| Shift      | `__ashl__`             | `<<`        |
|            | `__ashl_checked__`     | `<<?`       |
|            | `__ashr__`             | `>>`        |
|            | `__lshl__`             | `<<<`       |
|            | `__lshr__`             | `>>>`       |
| Index      | `__getitem__`          | `[]` (get)  |
|            | `__setitem__`          | `[]` (set)  |
| Unwrap     | `__unwrap__`           | `??`        |

---

## Summary

| Category        | Operators                            | Overloadable |
|-----------------|--------------------------------------|--------------|
| Standard Math   | `+`, `-`, `*`, `/`, `//`, `%`, `**`  | Yes          |
| Text            | `+` (concat), `*` (repeat)           | Yes          |
| Wrapping Math   | `+%`, `-%`, `*%`, `**%`              | Yes          |
| Saturating Math | `+^`, `-^`, `*^`, `**^`              | Yes          |
| Checked Math    | `+?`, `-?`, `*?`, `//?`, `%?`, `**?` | Yes          |
| Equality        | `==`, `!=`                           | Yes          |
| Identity        | `===`, `!==`                         | No           |
| Ordering        | `<`, `<=`, `>`, `>=`                 | Yes          |
| Logical         | `and`, `or`, `not`                   | No           |
| Bitwise         | `&`, `\|`, `^`, `~`                  | Yes          |
| Shift           | `<<`, `<<?`, `>>`, `<<<`, `>>>`      | Yes          |
| Assignment      | `=`, `+=`, `-=`, `*=`, `/=`, etc.    | No           |
| Range           | `to`, `downto`, `by`                 | No           |
| Type            | `is`                                 | No           |
| Access          | `.`, `[]`, `()`                      | Partial      |
| Optional        | `?.`, `??`                           | No           |

## See Also

- [RazorForge Operator Overloading](RazorForge-Operator-Overloading.md) - Complete guide to operator overloading
- [Suflae Operator Overloading](Suflae-Operator-Overloading.md) - Complete guide to operator overloading
- [RazorForge Routines](RazorForge-Routines.md) - Operator overloading methods
- [Numeric Types](Numeric-Types.md) - Numeric type operations
- [Pattern Matching](Pattern-Matching.md) - `is` operator in patterns
