# Operators in Suflae

## Table of Contents

- [Overview](#overview)
- [Operator Precedence](#operator-precedence)
- [Type Capability Matrix](#type-capability-matrix)
- [Arithmetic Operators](#arithmetic-operators)
- [Comparison Operators](#comparison-operators)
- [Logical Operators](#logical-operators)
- [Bitwise Operators](#bitwise-operators)
- [Shift Operators](#shift-operators)
- [Text Operators](#text-operators)
- [Index Operators](#index-operators)
- [Range Operators](#range-operators)
- [Optional Operators](#optional-operators)
- [Assignment Operators](#assignment-operators)
- [Best Practices](#best-practices)
- [Common Patterns](#common-patterns)

---

## Overview

Suflae provides a comprehensive set of operators that can be overloaded by implementing **dunder methods**
(double-underscore methods like `__add__`, `__eq__`, etc.).

### Key Principles

1. **Explicit dunder methods** - Operators map directly to methods
2. **Type-specific availability** - Not all types can overload all operators
3. **No automatic symmetry** - `a + b` and `b + a` are separate implementations
4. **Compiler-enforced consistency** - Some operators auto-generate complementary methods

### Quick Example

```suflae
record Vector2:
    x: Decimal
    y: Decimal

routine Vector2.__add__(you: Vector2) -> Vector2:
    return Vector2(x: me.x + you.x, y: me.y + you.y)

let v1 = Vector2(x: 1.0, y: 2.0)
let v2 = Vector2(x: 3.0, y: 4.0)
let v3 = v1 + v2  # Calls Vector2.__add__(Vector2)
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

## Type Capability Matrix

Which types can overload which operators:

| Operator Category                    | record | entity | choice | variant |
|--------------------------------------|--------|--------|--------|---------|
| **Equality** (`==`, `!=`)            | ✅      | ✅      | ✅      | ❌       |
| **Ordering** (`<`, `<=`, `>`, `>=`)  | ✅      | ✅      | ✅      | ❌       |
| **Arithmetic** (`+`, `-`, `*`, etc.) | ✅      | ✅      | ❌      | ❌       |
| **Text** (`+`, `*`)                  | ✅      | ✅      | ❌      | ❌       |
| **Bitwise** (`&`, `\|`, `^`, `~`)    | ✅      | ✅      | ❌      | ❌       |
| **Shift** (`<<`, `>>`, etc.)         | ✅      | ✅      | ❌      | ❌       |
| **Index** (`[]`)                     | ❌      | ✅      | ❌      | ❌       |

**Key Restrictions:**

- **Variants** - Cannot overload ANY operators (compiler-managed discriminated unions)
- **Choices** - Can only overload equality and ordering
- **Records** - Cannot implement index operators (value types, not containers)
- **Entities** - Can overload all applicable operators

---

## Arithmetic Operators

### Standard Arithmetic

| Operator | Name           | Method         | Example  | Applicable To                                            |
|----------|----------------|----------------|----------|----------------------------------------------------------|
| `+`      | Addition       | `__add__`      | `a + b`  | `SN`, `UN`, `FN`, `DN`, `Integer`, `Decimal`, `Fraction` |
| `-`      | Subtraction    | `__sub__`      | `a - b`  | `SN`, `UN`, `FN`, `DN`, `Integer`, `Decimal`, `Fraction` |
| `*`      | Multiplication | `__mul__`      | `a * b`  | `SN`, `UN`, `FN`, `DN`, `Integer`, `Decimal`, `Fraction` |
| `/`      | Division       | `__truediv__`  | `a / b`  | `FN`, `DN`, `Integer`, `Decimal`, `Fraction`             |
| `//`     | Floor Division | `__floordiv__` | `a // b` | `SN`, `UN`, `Integer`                                    |
| `%`      | Remainder      | `__mod__`      | `a % b`  | `SN`, `UN`, `Integer`                                    |
| `**`     | Power          | `__pow__`      | `a ** b` | `SN`, `UN`, `FN`, `DN`, `Integer`, `Decimal`, `Fraction` |
| `-`      | Negation       | `__neg__`      | `-a`     | `SN`, `FN`, `DN`, `Integer`, `Decimal`, `Fraction`       |

**Note:** Suflae's arbitrary precision types never overflow. Division by zero still throws an error.

```suflae
let big = 999999999999999999999999 ** 42  # No overflow!
let ratio = 22 / 7  # Returns exact Fraction
let precise = 0.1 + 0.2  # Exactly 0.3
```

### Wrapping Arithmetic (`+%`, `-%`, `*%`, `**%`)

Wrapping arithmetic wraps around on overflow (modular arithmetic). Useful when working with fixed-width types:

| Operator | Name              | Method         | Example   | Applicable To |
|----------|-------------------|----------------|-----------|---------------|
| `+%`     | Wrapping Add      | `__add_wrap__` | `a +% b`  | `SN`, `UN`    |
| `-%`     | Wrapping Subtract | `__sub_wrap__` | `a -% b`  | `SN`, `UN`    |
| `*%`     | Wrapping Multiply | `__mul_wrap__` | `a *% b`  | `SN`, `UN`    |
| `**%`    | Wrapping Power    | `__pow_wrap__` | `a **% b` | `SN`, `UN`    |

```suflae
let a: U8 = 250
let b: U8 = 10
let result = a +% b  # 4 (wraps around: 260 % 256)
```

### Saturating Arithmetic (`+^`, `-^`, `*^`, `**^`)

Saturating arithmetic clamps to min/max on overflow:

| Operator | Name                | Method        | Example   | Applicable To |
|----------|---------------------|---------------|-----------|---------------|
| `+^`     | Saturating Add      | `__add_sat__` | `a +^ b`  | `SN`, `UN`    |
| `-^`     | Saturating Subtract | `__sub_sat__` | `a -^ b`  | `SN`, `UN`    |
| `*^`     | Saturating Multiply | `__mul_sat__` | `a *^ b`  | `SN`, `UN`    |
| `**^`    | Saturating Power    | `__pow_sat__` | `a **^ b` | `SN`, `UN`    |

```suflae
let a: U8 = 250
let b: U8 = 10
let result = a +^ b  # 255 (clamped to max)
```

### Checked Arithmetic (`+?`, `-?`, `*?`, `//?`, `%?`, `**?`)

Checked arithmetic returns `Maybe<T>`:

| Operator | Name                   | Method                 | Example   | Applicable To |
|----------|------------------------|------------------------|-----------|---------------|
| `+?`     | Checked Add            | `__add_checked__`      | `a +? b`  | `SN`, `UN`    |
| `-?`     | Checked Subtract       | `__sub_checked__`      | `a -? b`  | `SN`, `UN`    |
| `*?`     | Checked Multiply       | `__mul_checked__`      | `a *? b`  | `SN`, `UN`    |
| `//?`    | Checked Floor Division | `__floordiv_checked__` | `a //? b` | `SN`, `UN`    |
| `%?`     | Checked Remainder      | `__mod_checked__`      | `a %? b`  | `SN`, `UN`    |
| `**?`    | Checked Power          | `__pow_checked__`      | `a **? b` | `SN`, `UN`    |

```suflae
let a: S32 = S32_MAX
let b: S32 = 1
let result = a +? b  # none (overflow detected)

when result:
    is none => show("Overflow!")
    else value => show(f"Result: {value}")
```

### Overloading Arithmetic

```suflae
record Vector3:
    x: Decimal
    y: Decimal
    z: Decimal

routine Vector3.__add__(you: Vector3) -> Vector3:
    return Vector3(
        x: me.x + you.x,
        y: me.y + you.y,
        z: me.z + you.z
    )

routine Vector3.__sub__(you: Vector3) -> Vector3:
    return Vector3(
        x: me.x - you.x,
        y: me.y - you.y,
        z: me.z - you.z
    )

routine Vector3.__mul__(scalar: Decimal) -> Vector3:
    return Vector3(
        x: me.x * scalar,
        y: me.y * scalar,
        z: me.z * scalar
    )

routine Vector3.__neg__() -> Vector3:
    return Vector3(x: -me.x, y: -me.y, z: -me.z)

# Usage
let v1 = Vector3(x: 1.0, y: 2.0, z: 3.0)
let v2 = Vector3(x: 4.0, y: 5.0, z: 6.0)

let sum = v1 + v2        # Vector3(5.0, 7.0, 9.0)
let diff = v2 - v1       # Vector3(3.0, 3.0, 3.0)
let scaled = v1 * 2.0    # Vector3(2.0, 4.0, 6.0)
let negated = -v1        # Vector3(-1.0, -2.0, -3.0)
```

### Asymmetric Operators

Remember: `a + b` and `b + a` are DIFFERENT implementations!

```suflae
# Vector * Scalar
routine Vector3.__mul__(scalar: Decimal) -> Vector3:
    return Vector3(x: me.x * scalar, y: me.y * scalar, z: me.z * scalar)

# Scalar * Vector (different type!)
routine Decimal.__mul__(vec: Vector3) -> Vector3:
    return Vector3(x: me * vec.x, y: me * vec.y, z: me * vec.z)

let v = Vector3(x: 1.0, y: 2.0, z: 3.0)
let scaled1 = v * 2.0    # Calls Vector3.__mul__(Decimal)
let scaled2 = 2.0 * v    # Calls Decimal.__mul__(Vector3)
```

### Overloading Wrapping/Saturating/Checked

```suflae
record FixedPoint:
    value: S32

routine FixedPoint.__add_wrap__(you: FixedPoint) -> FixedPoint:
    return FixedPoint(value: me.value +% you.value)

routine FixedPoint.__add_sat__(you: FixedPoint) -> FixedPoint:
    return FixedPoint(value: me.value +^ you.value)

routine FixedPoint.__add_checked__(you: FixedPoint) -> Maybe<FixedPoint>:
    let result = me.value +? you.value
    when result:
        is none => return none
        else v => return FixedPoint(value: v)
```

### Division Details

#### True Division (`/`)

For `Integer` type, `/` returns `Fraction` (exact rational):

```suflae
let a: Integer = 5
let b: Integer = 2
let result = a / b  # Fraction(5/2) - exact rational result!

let price: Decimal = 19.99
let count: Decimal = 3.0
let each = price / count  # Exact decimal result
```

| Type       | `/` Support | Returns    | Notes                   |
|------------|-------------|------------|-------------------------|
| `Integer`  | Yes         | `Fraction` | Exact rational result   |
| `Decimal`  | Yes         | `Decimal`  | Exact decimal division  |
| `Fraction` | Yes         | `Fraction` | Exact rational division |

#### Floor Division (`//`) - Euclidean

Returns the quotient using **Euclidean division**:

```suflae
let quot1 = 7 // 3    # 2
let quot2 = -7 // 3   # -3 (not -2!)
let quot3 = 7 // -3   # -2
let quot4 = -7 // -3  # 2
```

#### Remainder (`%`) - Always Non-Negative

Returns the **Euclidean remainder** (always non-negative):

```suflae
let rem1 = 7 % 3     # 1
let rem2 = -7 % 3    # 2 (not -1!)
let rem3 = -8 % 3    # 1 (not -2!)

# Invariant: a == (a // b) * b + (a % b)
# And: 0 <= (a % b) < |b|
```

### Type Promotions

Suflae's arbitrary precision types support implicit promotions:

```suflae
# Integer promotes to Fraction
let i: Integer = 5
let f: Fraction = 1/3
let result = i + f  # Fraction (Integer promoted)

# Integer and Fraction promote to Decimal
let i: Integer = 42
let d: Decimal = 3.14
let mixed = i + d  # Decimal (Integer promoted)

let f: Fraction = 1/2
let d: Decimal = 0.5
let exact = f + d  # Decimal (Fraction promoted)
```

**Promotion order:** `Integer` → `Fraction` → `Decimal`

---

## Comparison Operators

### Equality (Overloadable)

| Operator | Name      | Method   | Description                 |
|----------|-----------|----------|-----------------------------|
| `==`     | Equal     | `__eq__` | User-defined (overloadable) |
| `!=`     | Not Equal | `__ne__` | Compiler-generated          |

**Compiler guarantee:** Implement `__eq__`, get `__ne__` for free!

```suflae
record Point:
    x: Decimal
    y: Decimal

routine Point.__eq__(you: Point) -> Bool:
    return me.x == you.x and me.y == you.y

let p1 = Point(x: 1.0, y: 2.0)
let p2 = Point(x: 1.0, y: 2.0)
let p3 = Point(x: 3.0, y: 4.0)

p1 == p2  # true (calls Point.__eq__(Point))
p1 != p3  # true (compiler-generated)
```

### Identity (Non-overloadable)

| Operator | Name          | Example   | Applicable To |
|----------|---------------|-----------|---------------|
| `===`    | Identical     | `a === b` | Entity        |
| `!==`    | Not Identical | `a !== b` | Entity        |

```suflae
let a = User(name: "Alice")
let b = User(name: "Alice")

a == b   # true (same values - structural equality)
a === b  # false (different instances)
```

### Ordering (Overloadable via Comparable)

| Operator | Method    | Description                                      |
|----------|-----------|--------------------------------------------------|
| `<=>`    | `__cmp__` | Three-way comparison (returns ComparisonSign)    |
| `<`      | `__lt__`  | Less than (auto-generated from `__cmp__`)        |
| `<=`     | `__le__`  | Less or equal (auto-generated from `__cmp__`)    |
| `>`      | `__gt__`  | Greater than (auto-generated from `__cmp__`)     |
| `>=`     | `__ge__`  | Greater or equal (auto-generated from `__cmp__`) |

**Protocol:** Implement `__cmp__` to satisfy `Comparable`, compiler auto-generates `__lt__`, `__le__`, `__gt__`,
`__ge__`

```suflae
protocol Comparable:
    @readonly
    routine Me.__cmp__(you: Me) -> ComparisonSign

choice ComparisonSign:
    ME_SMALL   # me < you
    EQUAL      # me == you
    ME_LARGE   # me > you
```

**Example:**

```suflae
record Version:
    major: S32
    minor: S32
    patch: S32

@readonly
routine Version.__cmp__(you: Version) -> ComparisonSign:
    if me.major != you.major:
        return if me.major < you.major then ME_SMALL else ME_LARGE
    if me.minor != you.minor:
        return if me.minor < you.minor then ME_SMALL else ME_LARGE
    if me.patch < you.patch:
        return ME_SMALL
    if me.patch > you.patch:
        return ME_LARGE
    return EQUAL

let v1 = Version(major: 1, minor: 2, patch: 3)
let v2 = Version(major: 1, minor: 3, patch: 0)

v1 < v2   # true
v1 <= v2  # true
v2 > v1   # true
v1 <=> v2 # ME_SMALL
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

Logical operators are **not overloadable**.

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

| Operator | Name        | Method    | Example  | Applicable To         |
|----------|-------------|-----------|----------|-----------------------|
| `&`      | Bitwise AND | `__and__` | `a & b`  | `SN`, `UN`, `Integer` |
| `\|`     | Bitwise OR  | `__or__`  | `a \| b` | `SN`, `UN`, `Integer` |
| `^`      | Bitwise XOR | `__xor__` | `a ^ b`  | `SN`, `UN`, `Integer` |
| `~`      | Bitwise NOT | `__not__` | `~a`     | `SN`, `UN`, `Integer` |

```suflae
let flags = 0b1010
let mask = 0b1100

let result = flags & mask    # 0b1000
let combined = flags | mask  # 0b1110
let toggled = flags ^ mask   # 0b0110
```

### Overloading Bitwise

```suflae
record Permissions:
    bits: U32

preset READ: U32 = 0b001
preset WRITE: U32 = 0b010
preset EXECUTE: U32 = 0b100

routine Permissions.__and__(you: Permissions) -> Permissions:
    return Permissions(bits: me.bits & you.bits)

routine Permissions.__or__(you: Permissions) -> Permissions:
    return Permissions(bits: me.bits | you.bits)

routine Permissions.__xor__(you: Permissions) -> Permissions:
    return Permissions(bits: me.bits ^ you.bits)

routine Permissions.__not__() -> Permissions:
    return Permissions(bits: ~me.bits)

let read_write = Permissions(bits: READ | WRITE)
let full = Permissions(bits: READ | WRITE | EXECUTE)

let intersection = read_write & full   # READ | WRITE
let combined = read_write | full       # READ | WRITE | EXECUTE
```

---

## Shift Operators

| Operator | Name                | Method             | Applicable To         |
|----------|---------------------|--------------------|-----------------------|
| `<<`     | Left Shift          | `__ashl__`         | `SN`, `UN`, `Integer` |
| `<<?`    | Checked Left Shift  | `__ashl_checked__` | `SN`, `UN`            |
| `>>`     | Right Shift         | `__ashr__`         | `SN`, `UN`, `Integer` |
| `<<<`    | Logical Left Shift  | `__lshl__`         | `SN`, `UN`            |
| `>>>`    | Logical Right Shift | `__lshr__`         | `SN`, `UN`            |

```suflae
let x = 0b1010
let shifted_left = x << 2   # 0b101000
let shifted_right = x >> 1  # 0b0101
```

### Overloading Shifts

```suflae
record BitSet:
    bits: U64

routine BitSet.__ashl__(amount: U32) -> BitSet:
    return BitSet(bits: me.bits << amount)

routine BitSet.__ashr__(amount: U32) -> BitSet:
    return BitSet(bits: me.bits >> amount)

routine BitSet.__lshl__(amount: U32) -> BitSet:
    return BitSet(bits: me.bits <<< amount)

routine BitSet.__lshr__(amount: U32) -> BitSet:
    return BitSet(bits: me.bits >>> amount)

let bits = BitSet(bits: 0b1010)
let shifted_left = bits << 2    # 0b101000
let shifted_right = bits >> 1   # 0b0101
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

### Overloading Text Operators

```suflae
entity MutableString:
    private var buffer: List<Letter>

routine MutableString.__add__(you: MutableString) -> MutableString:
    let result = MutableString(buffer: List<Letter>())
    result.buffer.extend(me.buffer)
    result.buffer.extend(you.buffer)
    return result

routine MutableString.__mul__(count: Integer) -> MutableString:
    let result = MutableString(buffer: List<Letter>())
    for _ in 0 to count - 1:
        result.buffer.extend(me.buffer)
    return result
```

---

## Index Operators

| Operator   | Method        | Description  |
|------------|---------------|--------------|
| `[]` (get) | `__getitem__` | Read access  |
| `[]` (set) | `__setitem__` | Write access |

**Available for:** entities only (not records, choices, or variants)

```suflae
entity DynamicList<T>:
    private var buffer: pointer
    private var count: UAddr
    private var capacity: UAddr

routine DynamicList<T>.__getitem__(index: UAddr) -> T:
    if index >= me.count:
        throw IndexOutOfBoundsError(index: index, length: me.count)
    danger!:
        return me.buffer.offset(index).read()

routine DynamicList<T>.__setitem__(index: UAddr, value: T):
    if index >= me.count:
        throw IndexOutOfBoundsError(index: index, length: me.count)
    danger!:
        me.buffer.offset(index).write(value)

let arr = DynamicList<Integer>()
arr.add_last(10)
arr.add_last(20)

let val = arr[1]   # 20
arr[1] = 25        # Sets index 1 to 25
```

---

## Range Operators

| Syntax            | Description                  | Example              |
|-------------------|------------------------------|----------------------|
| `a to b`          | Range [a, b) exclusive upper | `0 to 10`            |
| `a to b by c`     | Range with step              | `0 to 100 by 5`      |
| `a downto b`      | Reverse range (a, b]         | `10 downto 0`        |
| `a downto b by c` | Reverse range with step      | `100 downto 0 by 10` |

```suflae
for i in 0 to 10:
    show(i)  # 0, 1, 2, ..., 9

for i in 10 downto 0:
    show(i)  # 10, 9, 8, ..., 1

for i in 0 to 100 by 5:
    show(i)  # 0, 5, 10, ..., 95
```

---

## Optional Operators

| Operator | Name           | Description                          |
|----------|----------------|--------------------------------------|
| `?.`     | Optional Chain | Safe navigation through Maybe values |
| `??`     | Coalesce       | Provide default for `none`/Error     |

The unwrap operator (`??`) is **NOT overloadable**. It's built-in for `Maybe<T>`, `Result<T>`, and `Lookup<T>` only.

```suflae
let name = user?.profile?.name
let value = maybe_value ?? default_value
```

### Behavior Summary

| Type        | `??` returns default when...         |
|-------------|--------------------------------------|
| `Maybe<T>`  | Value is `none`                      |
| `Result<T>` | Value is a `Crashable` error         |
| `Lookup<T>` | Value is `Crashable` error OR `none` |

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

## Best Practices

### 1. Use Three-Way Comparison

Implement `__cmp__` instead of individual comparison operators:

```suflae
# ✅ GOOD - Implement __cmp__, get all 4 comparison operators
@readonly
routine Point.__cmp__(you: Point) -> ComparisonSign:
    if me.x != you.x:
        return me.x <=> you.x
    return me.y <=> you.y

# ❌ BAD - Manually implementing each operator
routine Point.__lt__(you: Point) -> Bool:
    pass
routine Point.__le__(you: Point) -> Bool:
    pass
routine Point.__gt__(you: Point) -> Bool:
    pass
routine Point.__ge__(you: Point) -> Bool:
    pass
```

### 2. Respect Mathematical Properties

Maintain expected properties when possible:

- **Commutativity**: `a + b == b + a` (for addition)
- **Associativity**: `(a + b) + c == a + (b + c)`
- **Transitivity**: If `a < b` and `b < c`, then `a < c`
- **Reflexivity**: `a == a` should always be true

### 3. Consider Performance

```suflae
# ❌ BAD - Allocates new string every comparison
routine CaseInsensitiveString.__eq__(you: CaseInsensitiveString) -> Bool:
    return me.to_lower() == you.to_lower()  # Creates temp strings!

# ✅ GOOD - Direct character comparison
routine CaseInsensitiveString.__eq__(you: CaseInsensitiveString) -> Bool:
    if me.length() != you.length():
        return false
    for i in 0 to me.length() - 1:
        if me[i].to_lower() != you[i].to_lower():
            return false
    return true
```

### 4. Be Careful with Asymmetry

Only implement symmetric operators if they make sense:

```suflae
# ✅ GOOD - Only one direction makes sense
routine Text.__mul__(count: Integer) -> Text:
    pass
# "hello" * 3 = "hellohellohello"

# ❌ PROBABLY BAD - Does Integer * Text make sense?
routine Integer.__mul__(text: Text) -> Text:
    pass
# 3 * "hello" = ??? (confusing)
```

### 5. Document Non-Obvious Behavior

```suflae
### Matrix multiplication (NOT commutative!)
###
### Note: A * B is NOT equal to B * A for matrices
routine Matrix.__mul__(you: Matrix) -> Matrix:
    # Matrix multiplication implementation
    pass
```

---

## Common Patterns

### 1. Newtype Pattern

Wrap a primitive type with custom operators:

```suflae
record Meters:
    value: Decimal

record Seconds:
    value: Decimal

record MetersPerSecond:
    value: Decimal

routine Meters.__truediv__(time: Seconds) -> MetersPerSecond:
    return MetersPerSecond(value: me.value / time.value)

let distance = Meters(value: 100.0)
let time = Seconds(value: 10.0)
let speed = distance / time  # MetersPerSecond(10.0)
```

### 2. Fluent Builder Pattern

```suflae
entity QueryBuilder:
    private var conditions: List<Text>

routine QueryBuilder.__add__(condition: Text) -> QueryBuilder:
    me.conditions.add_last(condition)
    return me

let query = QueryBuilder()
    + "age > 18"
    + "active = true"
    + "role = 'admin'"
```

### 3. Equality with Tolerance

```suflae
record ApproximateValue:
    value: Decimal
    tolerance: Decimal

routine ApproximateValue.__eq__(you: ApproximateValue) -> Bool:
    let diff = (me.value - you.value).abs()
    let max_tolerance = if me.tolerance > you.tolerance then me.tolerance else you.tolerance
    return diff <= max_tolerance
```

### 4. Complex Numbers

```suflae
record Complex:
    real: Decimal
    imag: Decimal

routine Complex.__add__(you: Complex) -> Complex:
    return Complex(
        real: me.real + you.real,
        imag: me.imag + you.imag
    )

routine Complex.__mul__(you: Complex) -> Complex:
    # (a + bi) * (c + di) = (ac - bd) + (ad + bc)i
    return Complex(
        real: me.real * you.real - me.imag * you.imag,
        imag: me.real * you.imag + me.imag * you.real
    )
```

---

## See Also

- [Suflae Numeric Types](Suflae-Numeric-Types.md) - Numeric type details
- [Suflae Comparison Operators](Suflae-Comparison-Operators.md) - Comparison chaining
- [Suflae Records](Suflae-Records.md) - Record type details
- [Suflae Entities](Suflae-Entities.md) - Entity type details
- [Suflae Protocols](Suflae-Protocols.md) - Protocol system including Comparable
- [RazorForge Operators](RazorForge-Operators.md) - RazorForge version
