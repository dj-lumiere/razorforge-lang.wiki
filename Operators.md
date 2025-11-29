# Operators

## Overview

RazorForge and Suflae share the same operators with identical semantics. Operators can be overloaded by implementing the
corresponding dunder methods (`__add__`, `__eq__`, etc.).

---

## Arithmetic Operators

### Standard Arithmetic

| Operator | Name           | Method         | Example  |
|----------|----------------|----------------|----------|
| `+`      | Addition       | `__add__`      | `a + b`  |
| `-`      | Subtraction    | `__sub__`      | `a - b`  |
| `*`      | Multiplication | `__mul__`      | `a * b`  |
| `/`      | Division       | `__truediv__`  | `a / b`  |
| `//`     | Floor Division | `__floordiv__` | `a // b` |
| `%`      | Remainder      | `__mod__`      | `a % b`  |
| `**`     | Power          | `__pow__`      | `a ** b` |
| `-`      | Negation       | `__neg__`      | `-a`     |

**Note:** Standard arithmetic on integers can crash on overflow or division by zero. Use variant arithmetic for explicit
error handling.

### Wrapping Arithmetic (`+%`, `-%`, `*%`, `//%`, `%%`, `**%`)

Wrapping arithmetic wraps around on overflow (modular arithmetic):

| Operator | Name                    | Method              | Example   |
|----------|-------------------------|---------------------|-----------|
| `+%`     | Wrapping Add            | `__add_wrap__`      | `a +% b`  |
| `-%`     | Wrapping Subtract       | `__sub_wrap__`      | `a -% b`  |
| `*%`     | Wrapping Multiply       | `__mul_wrap__`      | `a *% b`  |
| `//%`    | Wrapping Floor Division | `__floordiv_wrap__` | `a //% b` |
| `%%`     | Wrapping Remainder      | `__mod_wrap__`      | `a %% b`  |
| `**%`    | Wrapping Power          | `__pow_wrap__`      | `a **% b` |

```razorforge
let a: u8 = 250
let b: u8 = 10
let result = a +% b  # 4 (wraps around: 260 % 256)
```

### Saturating Arithmetic (`+^`, `-^`, `*^`, `//^`, `%^`, `**^`)

Saturating arithmetic clamps to min/max on overflow:

| Operator | Name                      | Method             | Example   |
|----------|---------------------------|--------------------|-----------|
| `+^`     | Saturating Add            | `__add_sat__`      | `a +^ b`  |
| `-^`     | Saturating Subtract       | `__sub_sat__`      | `a -^ b`  |
| `*^`     | Saturating Multiply       | `__mul_sat__`      | `a *^ b`  |
| `//^`    | Saturating Floor Division | `__floordiv_sat__` | `a //^ b` |
| `%^`     | Saturating Remainder      | `__mod_sat__`      | `a %^ b`  |
| `**^`    | Saturating Power          | `__pow_sat__`      | `a **^ b` |

```razorforge
let a: u8 = 250
let b: u8 = 10
let result = a +^ b  # 255 (clamped to max)
```

### Checked Arithmetic (`+?`, `-?`, `*?`, `//?`, `%?`, `**?`)

Checked arithmetic returns `Maybe<T>`:

| Operator | Name                   | Method                 | Example   |
|----------|------------------------|------------------------|-----------|
| `+?`     | Checked Add            | `__add_checked__`      | `a +? b`  |
| `-?`     | Checked Subtract       | `__sub_checked__`      | `a -? b`  |
| `*?`     | Checked Multiply       | `__mul_checked__`      | `a *? b`  |
| `//?`    | Checked Floor Division | `__floordiv_checked__` | `a //? b` |
| `%?`     | Checked Remainder      | `__mod_checked__`      | `a %? b`  |
| `**?`    | Checked Power          | `__pow_checked__`      | `a **? b` |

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

## Comparison Operators

### Equality (Non-overloadable)

| Operator | Name          | Example   |
|----------|---------------|-----------|
| `==`     | Equal         | `a == b`  |
| `!=`     | Not Equal     | `a != b`  |
| `===`    | Identical     | `a === b` |
| `!==`    | Not Identical | `a !== b` |

Equality operators are **non-overloadable** to ensure predictable, reliable behavior.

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
let c = a

a == b   # true (same values - structural equality)
a === b  # false (different instances)
a === c  # true (same instance)
```

| Operator    | Checks              | Use Case                   |
|-------------|---------------------|----------------------------|
| `==`/`!=`   | Structural equality | Are the values the same?   |
| `===`/`!==` | Identity equality   | Is this the same instance? |

**Behavior by type:**

- **Entity**: `==` compares field values, `===` checks same instance
- **Record**: `==` and `===` behave the same (value types have no identity beyond their values)
- **Resident**: `==` compares field values, `===` checks same instance

**Note:** For custom equality logic, use named methods like `.equals()` or `.matches()`.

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

---

## Logical Operators

| Operator | Name        | Example   |
|----------|-------------|-----------|
| `and`    | Logical AND | `a and b` |
| `or`     | Logical OR  | `a or b`  |
| `not`    | Logical NOT | `not a`   |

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

| Operator | Name        | Method    | Example  |
|----------|-------------|-----------|----------|
| `&`      | Bitwise AND | `__and__` | `a & b`  |
| `\|`     | Bitwise OR  | `__or__`  | `a \| b` |
| `^`      | Bitwise XOR | `__xor__` | `a ^ b`  |
| `~`      | Bitwise NOT | `__not__` | `~a`     |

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

---

## Type Operators

| Operator | Name       | Description                        |
|----------|------------|------------------------------------|
| `is`     | Type Check | Check if value is of specific type |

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
point.distance_to(other)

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
| 5     | `<<`, `>>`                       | Left          |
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

routine Vector2.__add__(other: Vector2) -> Vector2 {
    return Vector2(x: me.x + other.x, y: me.y + other.y)
}

routine Vector2.__sub__(other: Vector2) -> Vector2 {
    return Vector2(x: me.x - other.x, y: me.y - other.y)
}

routine Vector2.__mul__(scalar: f64) -> Vector2 {
    return Vector2(x: me.x * scalar, y: me.y * scalar)
}

routine Vector2.__neg__() -> Vector2 {
    return Vector2(x: -me.x, y: -me.y)
}

routine Vector2.__eq__(other: Vector2) -> bool {
    return me.x == other.x and me.y == other.y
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

---

## Summary

| Category        | Operators                            | Overloadable |
|-----------------|--------------------------------------|--------------|
| Standard Math   | `+`, `-`, `*`, `/`, `//`, `%`, `**`  | Yes          |
| Wrapping Math   | `+%`, `-%`, `*%`, `//%`, `%%`, `**%` | Yes          |
| Saturating Math | `+^`, `-^`, `*^`, `//^`, `%^`, `**^` | Yes          |
| Checked Math    | `+?`, `-?`, `*?`, `//?`, `%?`, `**?` | Yes          |
| Equality        | `==`, `!=`                           | No           |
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

- [RazorForge Routines](RazorForge-Routines.md) - Operator overloading methods
- [Numeric Types](Numeric-Types.md) - Numeric type operations
- [Pattern Matching](Pattern-Matching.md) - `is` operator in patterns
