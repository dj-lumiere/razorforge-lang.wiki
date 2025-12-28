# Operators in RazorForge

## Overview

RazorForge provides a comprehensive set of operators that can be overloaded by implementing the corresponding dunder
methods (`__add__`, `__eq__`, etc.).

---

## Arithmetic Operators

### Standard Arithmetic

| Operator | Name           | Method         | Example  | Applicable To          |
|----------|----------------|----------------|----------|------------------------|
| `+`      | Addition       | `__add__`      | `a + b`  | `sN`, `uN`, `fN`, `dN` |
| `-`      | Subtraction    | `__sub__`      | `a - b`  | `sN`, `uN`, `fN`, `dN` |
| `*`      | Multiplication | `__mul__`      | `a * b`  | `sN`, `uN`, `fN`, `dN` |
| `/`      | Division       | `__truediv__`  | `a / b`  | `fN`, `dN`             |
| `//`     | Floor Division | `__floordiv__` | `a // b` | `sN`, `uN`             |
| `%`      | Remainder      | `__mod__`      | `a % b`  | `sN`, `uN`             |
| `**`     | Power          | `__pow__`      | `a ** b` | `sN`, `uN`, `fN`, `dN` |
| `-`      | Negation       | `__neg__`      | `-a`     | `sN`, `fN`, `dN`       |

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
let a: U8 = 250
let b: U8 = 10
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
let a: U8 = 250
let b: U8 = 10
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
let a: S32 = S32_MAX
let b: S32 = 1
let result = a +? b  # None (overflow detected)

when result {
    is None => show("Overflow!")
    else value => show(f"Result: {value}")
}
```

---

## Text Operators

| Operator | Name          | Method    | Example         | Description                 |
|----------|---------------|-----------|-----------------|-----------------------------|
| `+`      | Concatenation | `__add__` | `text1 + text2` | Concatenate two text values |
| `*`      | Repetition    | `__mul__` | `text * count`  | Repeat text count times     |

```razorforge
let greeting = "Hello, " + "World!"  # "Hello, World!"
let separator = "-" * 40  # "----------------------------------------"
```

---

## Comparison Operators

### Equality (Overloadable)

| Operator | Name      | Method   | Example  |
|----------|-----------|----------|----------|
| `==`     | Equal     | `__eq__` | `a == b` |
| `!=`     | Not Equal | `__ne__` | `a != b` |

### Identity (Non-overloadable)

| Operator | Name          | Example   | Applicable To   |
|----------|---------------|-----------|-----------------|
| `===`    | Identical     | `a === b` | Entity/Resident |
| `!==`    | Not Identical | `a !== b` | Entity/Resident |

### Ordering (Overloadable)

| Operator | Name                  | Method   | Example  |
|----------|-----------------------|----------|----------|
| `<`      | Less Than             | `__lt__` | `a < b`  |
| `<=`     | Less Than or Equal    | `__le__` | `a <= b` |
| `>`      | Greater Than          | `__gt__` | `a > b`  |
| `>=`     | Greater Than or Equal | `__ge__` | `a >= b` |

### Equality vs Identity

```razorforge
let a = User(name: "Alice")
let b = User(name: "Alice")

a == b   # true (same values - structural equality)
a === b  # false (different instances)
```

### Chained Comparisons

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

| Operator | Name        | Example   | Applicable To |
|----------|-------------|-----------|---------------|
| `and`    | Logical AND | `a and b` | Bool          |
| `or`     | Logical OR  | `a or b`  | Bool          |
| `not`    | Logical NOT | `not a`   | Bool          |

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

---

## Bitwise Operators

| Operator | Name        | Method    | Example  | Available On |
|----------|-------------|-----------|----------|--------------|
| `&`      | Bitwise AND | `__and__` | `a & b`  | `sN`, `uN`   |
| `\|`     | Bitwise OR  | `__or__`  | `a \| b` | `sN`, `uN`   |
| `^`      | Bitwise XOR | `__xor__` | `a ^ b`  | `sN`, `uN`   |
| `~`      | Bitwise NOT | `__not__` | `~a`     | `sN`, `uN`   |

### Shift Operators

| Operator | Name                | Method             | Available On |
|----------|---------------------|--------------------|--------------|
| `<<`     | Left Shift          | `__ashl__`         | `sN`, `uN`   |
| `<<?`    | Checked Left Shift  | `__ashl_checked__` | `sN`, `uN`   |
| `>>`     | Right Shift         | `__ashr__`         | `sN`, `uN`   |
| `<<<`    | Logical Left Shift  | `__lshl__`         | `sN`, `uN`   |
| `>>>`    | Logical Right Shift | `__lshr__`         | `sN`, `uN`   |

```razorforge
let x: S32 = -3  # 0xFFFFFFFD

# Arithmetic shifts (sign-aware)
x << 1   # -6 (sign preserved, can crash on overflow)
x >> 1   # -2 (sign-extends)

# Logical shifts (raw bits)
x <<< 1  # 0xFFFFFFFA (just shifts bits, wraps)
x >>> 1  # 0x7FFFFFFE (zero-fills)
```

---

## Assignment Operators

### Compound Assignment

| Operator | Equivalent   |
|----------|--------------|
| `+=`     | `x = x + y`  |
| `-=`     | `x = x - y`  |
| `*=`     | `x = x * y`  |
| `/=`     | `x = x / y`  |
| `//=`    | `x = x // y` |
| `%=`     | `x = x % y`  |
| `**=`    | `x = x ** y` |
| `&=`     | `x = x & y`  |
| `\|=`    | `x = x \| y` |
| `^=`     | `x = x ^ y`  |
| `<<=`    | `x = x << y` |
| `>>=`    | `x = x >> y` |

---

## Range Operators

| Syntax            | Description               | Example              |
|-------------------|---------------------------|----------------------|
| `a to b`          | Inclusive range [a, b]    | `0 to 10`            |
| `a to b by c`     | Inclusive range with step | `0 to 100 by 5`      |
| `a downto b`      | Reverse inclusive range   | `10 downto 0`        |
| `a downto b by c` | Reverse range with step   | `100 downto 0 by 10` |

```razorforge
for i in 0 to 10 {
    show(i)
}

for i in 10 downto 0 {
    show(i)
}
```

---

## Access Operators

| Operator | Name          | Description                 |
|----------|---------------|-----------------------------|
| `.`      | Member Access | Access field or method      |
| `[]`     | Index Access  | Access element by index     |
| `()`     | Call          | Call routine or constructor |

---

## Optional Operators

| Operator | Name           | Description                          |
|----------|----------------|--------------------------------------|
| `?.`     | Optional Chain | Safe navigation through Maybe values |
| `??`     | Coalesce       | Provide default for None/Error       |

```razorforge
let name = user?.profile?.name
let value = maybe_value ?? default_value
```

---

## Operator Precedence

From highest to lowest:

| Level | Operators                        | Associativity |
|-------|----------------------------------|---------------|
| 1     | `()`, `[]`, `.`                  | Left          |
| 2     | `-` (unary), `~`, `not`          | Right         |
| 3     | `**`                             | Right         |
| 4     | `*`, `/`, `//`, `%`              | Left          |
| 5     | `+`, `-`                         | Left          |
| 6     | `<<`, `>>`, `<<<`, `>>>`         | Left          |
| 7     | `&`                              | Left          |
| 8     | `^`                              | Left          |
| 9     | `\|`                             | Left          |
| 10    | `==`, `!=`, `<`, `<=`, `>`, `>=` | Left          |
| 11    | `and`                            | Left          |
| 12    | `or`                             | Left          |
| 13    | `??`                             | Right         |
| 14    | `=`, `+=`, `-=`, etc.            | Right         |

---

## Operator Overloading

Operators are implemented via dunder methods:

```razorforge
record Vector2 {
    x: F64
    y: F64
}

routine Vector2.__add__(you: Vector2) -> Vector2 {
    return Vector2(x: me.x + you.x, y: me.y + you.y)
}

routine Vector2.__mul__(scalar: F64) -> Vector2 {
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
```

## See Also

- [RazorForge Numeric Operators](RazorForge-Numeric-Operators.md) - Numeric operations
- [RazorForge Comparison Operators](RazorForge-Comparison-Operators.md) - Comparison chaining
- [Suflae Operators](Suflae-Operators.md) - Suflae version
