# RazorForge Operator Overloading

## Table of Contents

- [Overview](#overview)
- [Type Capability Matrix](#type-capability-matrix)
- [Equality Operators](#equality-operators)
- [Ordering Operators (Comparable)](#ordering-operators-comparable)
- [Arithmetic Operators](#arithmetic-operators)
- [Text Operators](#text-operators)
- [Bitwise Operators](#bitwise-operators)
- [Shift Operators](#shift-operators)
- [Index Access Operators](#index-access-operators)
- [Unwrap Operator](#unwrap-operator)
- [Best Practices](#best-practices)
- [Common Patterns](#common-patterns)

---

## Overview

Operator overloading in RazorForge allows you to define custom behavior for operators on your own types. This is done by
implementing **dunder methods** (double-underscore methods like `__add__`, `__eq__`, etc.).

### Key Principles

1. **Explicit dunder methods** - Operators map directly to methods
2. **Type-specific availability** - Not all types can overload all operators
3. **No automatic symmetry** - `a + b` and `b + a` are separate implementations
4. **Compiler-enforced consistency** - Some operators auto-generate complementary methods

### Quick Example

```razorforge
record Vector2 {
    x: f64
    y: f64
}

routine Vector2.__add__(you: Vector2) -> Vector2 {
    return Vector2(x: me.x + you.x, y: me.y + you.y)
}

let v1 = Vector2(x: 1.0, y: 2.0)
let v2 = Vector2(x: 3.0, y: 4.0)
let v3 = v1 + v2  # Calls Vector2.__add__(Vector2)
```

---

## Type Capability Matrix

Which types can overload which operators:

| Operator Category                    | record | entity | choice | variant | resident |
|--------------------------------------|--------|--------|--------|---------|----------|
| **Equality** (`==`, `!=`)            | ✅      | ✅      | ✅      | ❌       | ✅        |
| **Ordering** (`<`, `<=`, `>`, `>=`)  | ✅      | ✅      | ✅      | ❌       | ✅        |
| **Arithmetic** (`+`, `-`, `*`, etc.) | ✅      | ✅      | ❌      | ❌       | ✅        |
| **Text** (`+`, `*`)                  | ✅      | ✅      | ❌      | ❌       | ✅        |
| **Bitwise** (`&`, `\|`, `^`, `~`)    | ✅      | ✅      | ❌      | ❌       | ✅        |
| **Shift** (`<<`, `>>`, etc.)         | ✅      | ✅      | ❌      | ❌       | ✅        |
| **Index** (`[]`)                     | ❌      | ✅      | ❌      | ❌       | ✅        |

**Key Restrictions:**

- **Variants** - Cannot overload ANY operators (compiler-managed discriminated unions)
- **Choices** - Can only overload equality and ordering
- **Records** - Cannot implement index operators (value types, not containers)
- **Entities/Residents** - Can overload all applicable operators

**Note:** The unwrap operator (`??`) is NOT overloadable. It's a built-in feature for `Maybe<T>`, `Result<T>`, and
`Lookup<T>` only.

---

## Equality Operators

### Overview

| Operator | Method   | Description                 |
|----------|----------|-----------------------------|
| `==`     | `__eq__` | User-defined (overloadable) |
| `!=`     | `__ne__` | Compiler-generated          |

**Compiler guarantee:** Implement `__eq__`, get `__ne__` for free!

### Basic Example

```razorforge
record Point {
    x: f64
    y: f64
}

# Implement just __eq__, compiler generates __ne__ automatically
routine Point.__eq__(you: Point) -> bool {
    return me.x == you.x and me.y == you.y
}

let p1 = Point(x: 1.0, y: 2.0)
let p2 = Point(x: 1.0, y: 2.0)
let p3 = Point(x: 3.0, y: 4.0)

p1 == p2  # true (calls Point.__eq__(Point))
p1 != p3  # true (compiler-generated Point.__ne__(Point))
```

### Custom Equality Semantics

```razorforge
# Case-insensitive username comparison
entity User {
    var username: Text
}

routine User.__eq__(you: User) -> bool {
    return me.username.to_lower() == you.username.to_lower()
}

let alice1 = User(username: "Alice")
let alice2 = User(username: "ALICE")

alice1 == alice2  # true (case-insensitive)
```

### Fuzzy Comparison

```razorforge
record Temperature {
    celsius: f64
}

# Temperature equality with epsilon tolerance
routine Temperature.__eq__(you: Temperature) -> bool {
    preset EPSILON: f64 = 0.001
    return (me.celsius - you.celsius).abs() < EPSILON
}

let t1 = Temperature(celsius: 20.0)
let t2 = Temperature(celsius: 20.0005)

t1 == t2  # true (within epsilon)
```

### Important Notes

- **`==` vs `===`**: Equality (`==`) can be overloaded, identity (`===`) cannot
- **Available for:** records, entities, choices, residents
- **NOT available for:** variants
- **Default behavior:** Compiler auto-generates structural equality for all fields

---

## Ordering Operators (Comparable)

### Overview

| Operator | Method    | Description                                      |
|----------|-----------|--------------------------------------------------|
| `<=>`    | `__cmp__` | Three-way comparison (returns ComparisonSign)    |
| `<`      | `__lt__`  | Less than (auto-generated from `__cmp__`)        |
| `<=`     | `__le__`  | Less or equal (auto-generated from `__cmp__`)    |
| `>`      | `__gt__`  | Greater than (auto-generated from `__cmp__`)     |
| `>=`     | `__ge__`  | Greater or equal (auto-generated from `__cmp__`) |

**Protocol:** Implement `__cmp__` to satisfy `Comparable`, compiler auto-generates `__lt__`, `__le__`, `__gt__`,
`__ge__`

### Comparable Protocol

The Comparable protocol uses **three-way comparison** - implement just `__cmp__` and the compiler generates all four
ordering operators:

```razorforge
protocol Comparable {
    @readonly
    routine Me.__cmp__(you: Me) -> ComparisonSign
}

choice ComparisonSign {
    LEFT_SMALL   # me < you
    EQUAL        # me == you
    RIGHT_SMALL  # me > you
}
```

**When you implement `Version.__cmp__(you: Version)`, the compiler automatically generates:**

- `Version.__lt__(you: Version) -> bool` - checks if `__cmp__` returns `LEFT_SMALL`
- `Version.__le__(you: Version) -> bool` - checks if `__cmp__` returns `LEFT_SMALL` or `EQUAL`
- `Version.__gt__(you: Version) -> bool` - checks if `__cmp__` returns `RIGHT_SMALL`
- `Version.__ge__(you: Version) -> bool` - checks if `__cmp__` returns `RIGHT_SMALL` or `EQUAL`

### Basic Example

```razorforge
record Version {
    major: s32
    minor: s32
    patch: s32
}

# Implement __cmp__ - compiler generates __lt__, __le__, __gt__, __ge__
@readonly
routine Version.__cmp__(you: Version) -> ComparisonSign {
    if me.major != you.major {
        return if me.major < you.major then LEFT_SMALL else RIGHT_SMALL
    }
    if me.minor != you.minor {
        return if me.minor < you.minor then LEFT_SMALL else RIGHT_SMALL
    }
    if me.patch < you.patch {
        return LEFT_SMALL
    }
    if me.patch > you.patch {
        return RIGHT_SMALL
    }
    return EQUAL
}

# That's it! All four comparison operators now work
let v1 = Version(major: 1, minor: 2, patch: 3)
let v2 = Version(major: 1, minor: 3, patch: 0)

v1 < v2   # true - uses Version.__lt__(Version) (compiler-generated from __cmp__)
v1 <= v2  # true - uses Version.__le__(Version) (compiler-generated from __cmp__)
v2 > v1   # true - uses Version.__gt__(Version) (compiler-generated from __cmp__)
```

### Comparable for Containers

```razorforge
# List<T> is Comparable if T is Comparable
entity List<T>
requires T follows Comparable {
    public private(set) var count: uaddr
    # ... implementation
}

@readonly
routine List<T>.__cmp__(you: List<T>) -> ComparisonSign
requires T follows Comparable {
    # Lexicographic comparison
    let min_len = if me.count < you.count then me.count else you.count

    for i in 0 to (min_len - 1) {
        when me[i] <=> you[i] {  # <=> calls __cmp__
            is LEFT_SMALL => return LEFT_SMALL
            is RIGHT_SMALL => return RIGHT_SMALL
            is EQUAL => continue  # Check next element
        }
    }

    # All equal so far, shorter list is "less"
    return me.count <=> you.count
}

# Compiler auto-generates __lt__, __le__, __gt__, __ge__ from __cmp__
```

### Important Notes

- **Comparable protocol** - Implement `__cmp__` returning `ComparisonSign`, compiler generates all 4 comparison
  operators
- **Three-way comparison operator** - `<=>` calls `__cmp__` directly
- **Built-in types** - All numeric types, Text, and comparable containers follow Comparable
- **Sorting requirement** - Collections require `T follows Comparable` for sorting
- **Chained comparisons** - `a < b < c` works with any Comparable type

---

## Arithmetic Operators

### Standard Arithmetic

| Operator | Method         | Description    |
|----------|----------------|----------------|
| `+`      | `__add__`      | Addition       |
| `-`      | `__sub__`      | Subtraction    |
| `*`      | `__mul__`      | Multiplication |
| `/`      | `__truediv__`  | Division       |
| `//`     | `__floordiv__` | Floor division |
| `%`      | `__mod__`      | Remainder      |
| `**`     | `__pow__`      | Power          |
| `-`      | `__neg__`      | Unary negation |

### Vector Math Example

```razorforge
record Vector3 {
    x: f64
    y: f64
    z: f64
}

# Vector addition
routine Vector3.__add__(you: Vector3) -> Vector3 {
    return Vector3(
        x: me.x + you.x,
        y: me.y + you.y,
        z: me.z + you.z
    )
}

# Vector subtraction
routine Vector3.__sub__(you: Vector3) -> Vector3 {
    return Vector3(
        x: me.x - you.x,
        y: me.y - you.y,
        z: me.z - you.z
    )
}

# Scalar multiplication
routine Vector3.__mul__(scalar: f64) -> Vector3 {
    return Vector3(
        x: me.x * scalar,
        y: me.y * scalar,
        z: me.z * scalar
    )
}

# Unary negation
routine Vector3.__neg__() -> Vector3 {
    return Vector3(x: -me.x, y: -me.y, z: -me.z)
}

# Dot product (different method, not operator)
routine Vector3.dot(you: Vector3) -> f64 {
    return me.x * you.x + me.y * you.y + me.z * you.z
}

# Usage
let v1 = Vector3(x: 1.0, y: 2.0, z: 3.0)
let v2 = Vector3(x: 4.0, y: 5.0, z: 6.0)

let sum = v1 + v2        # Vector3(5.0, 7.0, 9.0)
let diff = v2 - v1       # Vector3(3.0, 3.0, 3.0)
let scaled = v1 * 2.0    # Vector3(2.0, 4.0, 6.0)
let negated = -v1        # Vector3(-1.0, -2.0, -3.0)
let dot_product = v1.dot(v2)  # 32.0
```

### Asymmetric Operators

Remember: `a + b` and `b + a` are DIFFERENT implementations!

```razorforge
# Vector * Scalar
routine Vector3.__mul__(scalar: f64) -> Vector3 {
    return Vector3(x: me.x * scalar, y: me.y * scalar, z: me.z * scalar)
}

# Scalar * Vector (different type!)
routine f64.__mul__(vec: Vector3) -> Vector3 {
    return Vector3(x: me * vec.x, y: me * vec.y, z: me * vec.z)
}

let v = Vector3(x: 1.0, y: 2.0, z: 3.0)
let scaled1 = v * 2.0    # Calls Vector3.__mul__(f64)
let scaled2 = 2.0 * v    # Calls f64.__mul__(Vector3)
```

### Wrapping/Saturating/Checked Variants

Only applicable to fixed-size integers (`sN`, `uN`):

```razorforge
record FixedPoint {
    value: s32  # Fixed-point with 16 fractional bits
}

# Wrapping arithmetic
routine FixedPoint.__add_wrap__(you: FixedPoint) -> FixedPoint {
    return FixedPoint(value: me.value +% you.value)
}

# Saturating arithmetic
routine FixedPoint.__add_sat__(you: FixedPoint) -> FixedPoint {
    return FixedPoint(value: me.value +^ you.value)
}

# Checked arithmetic
routine FixedPoint.__add_checked__(you: FixedPoint) -> Maybe<FixedPoint> {
    let result = me.value +? you.value
    when result {
        is None => return None
        else v => return FixedPoint(value: v)
    }
}
```

---

## Text Operators

### Overview

| Operator | Method    | Description   |
|----------|-----------|---------------|
| `+`      | `__add__` | Concatenation |
| `*`      | `__mul__` | Repetition    |

Text operators are built-in for `Text<Letter>`/`TextBuffer<Letter>`/`FixedText<Letter>`/`FixedTextBuffer<Letter>`/
`ValueText<Letter>` types, but you can implement them for custom text-like types.

### Custom Text Type Example

```razorforge
entity MutableText {
    private var buffer: List<letter32>
}

# Concatenation
routine MutableText.__add__(you: MutableText) -> MutableText {
    let result = MutableText(buffer: List<letter32>())
    result.buffer.extend(me.buffer)
    result.buffer.extend(you.buffer)
    return result
}

# Repetition
routine MutableText.__mul__(count: Integral) -> MutableText {
    let result = MutableText(buffer: List<letter32>())
    for _ in 0 to count - 1 {
        result.buffer.extend(me.buffer)
    }
    return result
}

let str1 = MutableText.from_text("Hello")
let str2 = MutableText.from_text("World")

let concat = str1 + str2     # "HelloWorld"
let repeated = str1 * 3      # "HelloHelloHello"
```

### Note on Asymmetry

Only `Text * Integral` is supported by default. To support `Integral * Text`, implement `Integral.__mul__(you: Text)`.

---

## Bitwise Operators

### Overview

| Operator | Method    | Description |
|----------|-----------|-------------|
| `&`      | `__and__` | Bitwise AND |
| `\|`     | `__or__`  | Bitwise OR  |
| `^`      | `__xor__` | Bitwise XOR |
| `~`      | `__not__` | Bitwise NOT |

Primarily used for integer types, but can be useful for flags, permissions, etc.

### Flags Example

```razorforge
record Permissions {
    bits: u32
}

preset READ: u32 = 0b001
preset WRITE: u32 = 0b010
preset EXECUTE: u32 = 0b100

routine Permissions.__and__(you: Permissions) -> Permissions {
    return Permissions(bits: me.bits & you.bits)
}

routine Permissions.__or__(you: Permissions) -> Permissions {
    return Permissions(bits: me.bits | you.bits)
}

routine Permissions.__xor__(you: Permissions) -> Permissions {
    return Permissions(bits: me.bits ^ you.bits)
}

routine Permissions.__not__() -> Permissions {
    return Permissions(bits: ~me.bits)
}

routine Permissions.has(perm: u32) -> bool {
    return (me.bits & perm) == perm
}

let read_write = Permissions(bits: READ | WRITE)
let full = Permissions(bits: READ | WRITE | EXECUTE)

let intersection = read_write & full   # READ | WRITE
let combined = read_write | full       # READ | WRITE | EXECUTE
let toggled = read_write ^ full        # EXECUTE
let inverted = ~read_write             # ~(READ | WRITE)

read_write.has(READ)   # true
read_write.has(EXECUTE) # false
```

---

## Shift Operators

### Overview

| Operator | Method             | Description      |
|----------|--------------------|------------------|
| `<<`     | `__ashl__`         | Arithmetic left  |
| `<<?`    | `__ashl_checked__` | Checked left     |
| `>>`     | `__ashr__`         | Arithmetic right |
| `<<<`    | `__lshl__`         | Logical left     |
| `>>>`    | `__lshr__`         | Logical right    |

### Custom Shift Example

```razorforge
record BitSet {
    bits: u64
}

routine BitSet.__ashl__(amount: u32) -> BitSet {
    return BitSet(bits: me.bits << amount)
}

routine BitSet.__ashr__(amount: u32) -> BitSet {
    return BitSet(bits: me.bits >> amount)
}

routine BitSet.__lshl__(amount: u32) -> BitSet {
    return BitSet(bits: me.bits <<< amount)
}

routine BitSet.__lshr__(amount: u32) -> BitSet {
    return BitSet(bits: me.bits >>> amount)
}

let bits = BitSet(bits: 0b1010)
let shifted_left = bits << 2    # 0b101000
let shifted_right = bits >> 1   # 0b0101
```

---

## Index Access Operators

### Overview

| Operator   | Method        | Description  |
|------------|---------------|--------------|
| `[]` (get) | `__getitem__` | Read access  |
| `[]` (set) | `__setitem__` | Write access |

**Available for:** entities, residents only (not records, choices, or variants)

### List-like Example

```razorforge
entity DynamicList<T> {
    private var buffer: Snatched<T>
    private var count: uaddr
    private var capacity: uaddr
}

routine DynamicList<T>.__getitem__(index: uaddr) -> T {
    if index >= me.count {
        throw IndexOutOfBoundsError(index: index, length: me.count)
    }
    danger! {
        # SAFETY: Index is validated above
        return me.buffer.offset(index).read()
    }
}

routine DynamicList<T>.__setitem__(index: uaddr, value: T) {
    if index >= me.count {
        throw IndexOutOfBoundsError(index: index, length: me.count)
    }
    danger! {
        # SAFETY: Index is validated above
        me.buffer.offset(index).write(value)
    }
}

let arr = DynamicList<s32>()
arr.push(10)
arr.push(20)
arr.push(30)

let val = arr[1]   # 20 (calls DynamicList<s32>.__getitem__(uaddr))
arr[1] = 25        # Calls DynamicList<s32>.__setitem__(uaddr, s32)
```

### Dictionary-like Example

```razorforge
entity StringDict<V> {
    private var buckets: List<List<(Text, V)>>
}

routine StringDict<V>.__getitem__(key: Text) -> V {
    let bucket = me.get_bucket(key)
    for (k, v) in bucket {
        if k == key {
            return v
        }
    }
    throw KeyNotFoundError(key: key)
}

routine StringDict<V>.__setitem__(key: Text, value: V) {
    let bucket = me.get_bucket(key)
    for i in 0 to bucket.count - 1 {
        if bucket[i].0 == key {
            bucket[i] = (key, value)
            return
        }
    }
    bucket.push((key, value))
}

let dict = StringDict<s32>()
dict["Alice"] = 30    # Calls StringDict<s32>.__setitem__(Text, s32)
dict["Bob"] = 25

let age = dict["Alice"]  # 30 (calls StringDict<s32>.__getitem__(Text))
```

---

## Unwrap Operator

### Overview

The unwrap operator (`??`) is a **built-in, non-overloadable** operator that works exclusively with:

- `Maybe<T>` - provides default for `None`
- `Result<T>` - provides default for errors
- `Lookup<T>` - provides default for `None` or errors

**You cannot implement `__unwrap__` for custom types.** This operator is hardcoded for these three types only.

### Maybe<T> Example

```razorforge
# Maybe<T> - None | T
let maybe_value: Maybe<s32> = None
let value = maybe_value ?? 42  # 42 (default, since None)

let some_value: Maybe<s32> = 10
let value2 = some_value ?? 42  # 10 (unwrapped value)
```

### Result<T> Example

```razorforge
# Result<T> - Crashable | T
routine parse!(text: Text) -> s32 {
    # Can throw errors
}

let result = check_parse("not a number")  # Returns Result<s32>
let value = result ?? 0  # 0 (default, since error occurred)

let ok_result = check_parse("42")
let value2 = ok_result ?? 0  # 42 (unwrapped value)
```

### Lookup<T> Example

```razorforge
# Lookup<T> - Crashable | None | T
routine find_user(id: s32) -> User {
    # Can throw errors OR return absent
}

let lookup = find_user(999)  # Returns Lookup<User>
let default_user = User(name: "Guest")

# Provides default if error OR None
let user = lookup ?? default_user
```

### Behavior Summary

| Type        | `??` returns default when...         |
|-------------|--------------------------------------|
| `Maybe<T>`  | Value is `None`                      |
| `Result<T>` | Value is a `Crashable` error         |
| `Lookup<T>` | Value is `Crashable` error OR `None` |

---

## Best Practices

### 1. Implement Complete Sets

If you implement one comparison operator, implement all related ones:

```razorforge
# ❌ BAD - Incomplete
routine Point.__eq__(you: Point) -> bool { ... }
# Missing: __ne__ (but compiler generates this)

# ❌ BAD - Incomplete Comparable
routine Point.__lt__(you: Point) -> bool { ... }
# Missing: __le__, __gt__, __ge__

# ✅ GOOD - Complete Comparable
routine Point.__lt__(you: Point) -> bool { ... }
routine Point.__le__(you: Point) -> bool { ... }
routine Point.__gt__(you: Point) -> bool { ... }
routine Point.__ge__(you: Point) -> bool { ... }
```

### 2. Respect Mathematical Properties

Maintain expected properties when possible:

- **Commutativity**: `a + b == b + a` (for addition)
- **Associativity**: `(a + b) + c == a + (b + c)`
- **Transitivity**: If `a < b` and `b < c`, then `a < c`
- **Reflexivity**: `a == a` should always be true

### 3. Consider Performance

```razorforge
# ❌ BAD - Allocates new string every comparison
routine CaseInsensitiveString.__eq__(you: CaseInsensitiveString) -> bool {
    return me.to_lower() == you.to_lower()  # Creates temp strings!
}

# ✅ GOOD - Direct character comparison
routine CaseInsensitiveString.__eq__(you: CaseInsensitiveString) -> bool {
    if me.length() != you.length() {
        return false
    }
    for i in 0 to me.length() - 1 {
        if me[i].to_lower() != you[i].to_lower() {
            return false
        }
    }
    return true
}
```

### 4. Be Careful with Asymmetry

Only implement symmetric operators if they make sense:

```razorforge
# ✅ GOOD - Only one direction makes sense
routine Text.__mul__(count: Integral) -> Text { ... }
# "hello" * 3 = "hellohellohello"

# ❌ PROBABLY BAD - Does Integral * Text make sense?
routine Integral.__mul__(text: Text) -> Text { ... }
# 3 * "hello" = ??? (confusing)
```

### 5. Document Non-Obvious Behavior

```razorforge
### Matrix multiplication (NOT commutative!)
###
### Note: A * B is NOT equal to B * A for matrices
routine Matrix.__mul__(you: Matrix) -> Matrix {
    # Matrix multiplication implementation
}
```

---

## Common Patterns

### 1. Newtype Pattern

Wrap a primitive type with custom operators:

```razorforge
record Meters {
    value: f64
}

record Seconds {
    value: f64
}

record MetersPerSecond {
    value: f64
}

# Meters / Seconds = MetersPerSecond
routine Meters.__truediv__(time: Seconds) -> MetersPerSecond {
    return MetersPerSecond(value: me.value / time.value)
}

let distance = Meters(value: 100.0)
let time = Seconds(value: 10.0)
let speed = distance / time  # MetersPerSecond(10.0)
```

### 2. Fluent Builder Pattern

```razorforge
entity QueryBuilder {
    private var conditions: List<Text>
}

# Chaining with +
routine QueryBuilder.__add__(condition: Text) -> QueryBuilder {
    me.conditions.push(condition)
    return me
}

let query = QueryBuilder()
    + "age > 18"
    + "active = true"
    + "role = 'admin'"
```

### 3. Equality with Tolerance

```razorforge
record ApproximateValue {
    value: f64
    tolerance: f64
}

routine ApproximateValue.__eq__(you: ApproximateValue) -> bool {
    let diff = (me.value - you.value).abs()
    let max_tolerance = if me.tolerance > you.tolerance {
        me.tolerance
    } else {
        you.tolerance
    }
    return diff <= max_tolerance
}
```

### 4. Composite Operators

```razorforge
record Complex {
    real: f64
    imag: f64
}

routine Complex.__add__(you: Complex) -> Complex {
    return Complex(
        real: me.real + you.real,
        imag: me.imag + you.imag
    )
}

routine Complex.__mul__(you: Complex) -> Complex {
    # (a + bi) * (c + di) = (ac - bd) + (ad + bc)i
    return Complex(
        real: me.real * you.real - me.imag * you.imag,
        imag: me.real * you.imag + me.imag * you.real
    )
}
```

---

## See Also

- [Operators](Operators.md) - Complete operator reference
- [RazorForge Records](RazorForge-Records.md) - Record type details
- [RazorForge Entities](RazorForge-Entities.md) - Entity type details
- [RazorForge Protocols](RazorForge-Protocols.md) - Protocol system including Comparable
