# Operators in Suflae

## Overview

Suflae provides a comprehensive set of operators that can be overloaded by implementing the corresponding dunder
methods (`__add__`, `__eq__`, etc.).

---

## Arithmetic Operators

### Standard Arithmetic

| Operator | Name           | Method         | Example  | Applicable To                    |
|----------|----------------|----------------|----------|----------------------------------|
| `+`      | Addition       | `__add__`      | `a + b`  | `Integer`, `Fraction`, `Decimal` |
| `-`      | Subtraction    | `__sub__`      | `a - b`  | `Integer`, `Fraction`, `Decimal` |
| `*`      | Multiplication | `__mul__`      | `a * b`  | `Integer`, `Fraction`, `Decimal` |
| `/`      | Division       | `__truediv__`  | `a / b`  | `Integer`, `Fraction`, `Decimal` |
| `//`     | Floor Division | `__floordiv__` | `a // b` | `Integer`                        |
| `%`      | Remainder      | `__mod__`      | `a % b`  | `Integer`                        |
| `**`     | Power          | `__pow__`      | `a ** b` | `Integer`, `Fraction`, `Decimal` |
| `-`      | Negation       | `__neg__`      | `-a`     | `Integer`, `Fraction`, `Decimal` |

**Note:** Suflae's arbitrary precision types never overflow. Division by zero still throws an error.

```suflae
let big = 999999999999999999999999 ** 42  # No overflow!
let ratio = 22 / 7  # Returns exact Fraction
let precise = 0.1 + 0.2  # Exactly 0.3
```

---

## Text Operators

| Operator | Name          | Method    | Example         | Description                 |
|----------|---------------|-----------|-----------------|-----------------------------|
| `+`      | Concatenation | `__add__` | `text1 + text2` | Concatenate two text values |
| `*`      | Repetition    | `__mul__` | `text * count`  | Repeat text count times     |

```suflae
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

| Operator | Name          | Example   | Applicable To |
|----------|---------------|-----------|---------------|
| `===`    | Identical     | `a === b` | Entity        |
| `!==`    | Not Identical | `a !== b` | Entity        |

### Ordering (Overloadable)

| Operator | Name                  | Method   | Example  |
|----------|-----------------------|----------|----------|
| `<`      | Less Than             | `__lt__` | `a < b`  |
| `<=`     | Less Than or Equal    | `__le__` | `a <= b` |
| `>`      | Greater Than          | `__gt__` | `a > b`  |
| `>=`     | Greater Than or Equal | `__ge__` | `a >= b` |

### Equality vs Identity

```suflae
let a = User(name: "Alice")
let b = User(name: "Alice")

a == b   # true (same values - structural equality)
a === b  # false (different instances)
```

### Chained Comparisons

```suflae
if 0 <= index < length:
    # Valid index

if min <= value <= max:
    # In range
```

---

## Logical Operators

| Operator | Name        | Example   | Applicable To |
|----------|-------------|-----------|---------------|
| `and`    | Logical AND | `a and b` | Bool          |
| `or`     | Logical OR  | `a or b`  | Bool          |
| `not`    | Logical NOT | `not a`   | Bool          |

```suflae
if condition1 and condition2:
    # Both true

if condition1 or condition2:
    # At least one true

if not condition:
    # Condition is false
```

---

## Bitwise Operators

| Operator | Name        | Method    | Example  | Available On |
|----------|-------------|-----------|----------|--------------|
| `&`      | Bitwise AND | `__and__` | `a & b`  | `Integer`    |
| `\|`     | Bitwise OR  | `__or__`  | `a \| b` | `Integer`    |
| `^`      | Bitwise XOR | `__xor__` | `a ^ b`  | `Integer`    |
| `~`      | Bitwise NOT | `__not__` | `~a`     | `Integer`    |

### Shift Operators

| Operator | Name        | Method     | Available On |
|----------|-------------|------------|--------------|
| `<<`     | Left Shift  | `__ashl__` | `Integer`    |
| `>>`     | Right Shift | `__ashr__` | `Integer`    |

```suflae
let flags = 0b1010
let mask = 0b1100

let result = flags & mask    # 0b1000
let combined = flags | mask  # 0b1110
let toggled = flags ^ mask   # 0b0110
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

```suflae
for i in 0 to 10:
    show(i)

for i in 10 downto 0:
    show(i)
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

```suflae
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
| 6     | `<<`, `>>`                       | Left          |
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

```suflae
record Vector2:
    x: Decimal
    y: Decimal

routine Vector2.__add__(you: Vector2) -> Vector2:
    return Vector2(x: me.x + you.x, y: me.y + you.y)

routine Vector2.__mul__(scalar: Decimal) -> Vector2:
    return Vector2(x: me.x * scalar, y: me.y * scalar)

routine Vector2.__neg__() -> Vector2:
    return Vector2(x: -me.x, y: -me.y)

# Usage
let v1 = Vector2(x: 1.0, y: 2.0)
let v2 = Vector2(x: 3.0, y: 4.0)
let v3 = v1 + v2        # Vector2(x: 4.0, y: 6.0)
let v4 = v1 * 2.0       # Vector2(x: 2.0, y: 4.0)
```

## See Also

- [Suflae Numeric Operators](Suflae-Numeric-Operators.md) - Numeric operations
- [Suflae Comparison Operators](Suflae-Comparison-Operators.md) - Comparison chaining
- [RazorForge Operators](RazorForge-Operators.md) - RazorForge version
