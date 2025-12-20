# Generics and Type Requirements

## Type Parameters

Both Suflae and RazorForge support generic types with type parameters:

```razorforge
record Container<T> {
    value: T
}

routine Container<T>.process(item: T) -> T {
    return item
}
```

```suflae
entity Container<T>:
    var value: T

routine Container<T>.process(item: T) -> T:
    return item
```

---

## Type Constraints with `requires` Clause

Type constraints use the `requires` keyword on a separate line, **not indented**, after the type declaration:

### Syntax Style

```razorforge
# ✅ GOOD - requires clause on separate line, not indented, brace follows
record Processor<T>
requires T follows Container {
    items: List<T>
}

# ✅ GOOD - Simple single constraint can be inline with body
record Simple<T> requires T follows Integral {
    value: T
}

# ❌ BAD - requires clause inline without body (must have body or use separate line)
record Simple<T> requires T follows Integral

# ❌ BAD - Brace on the next line
record Processor<T>
requires T follows Container
{
    items: List<T>
}

# ❌ BAD - Indented (looks like a block)
record Processor<T>
    requires T follows Container {
    items: List<T>
}

# ❌ BAD - Multiple constraints on one line (too long, unreadable)
record Widget<T> requires T follows Drawable, Clickable, Serializable {
    component: T
}

# ❌ BAD - Using colon instead of 'follows' keyword
record Processor<T> requires T: Container {
    items: T
}

# ❌ BAD - Using colon instead of 'is' keyword
record ValueBox<T> requires T is record {
    value: T
}

# ❌ BAD - Colon syntax is not supported
record Container<T: Comparable> {
    item: T
}
```

```suflae
# ✅ GOOD - requires clause on separate line, not indented
entity Processor<T>
requires T follows Container:
    var items: List<T>
# ✅ GOOD - Simple single constraint can be inline with body
record Simple<T> requires T follows Integral:
    var value: T

# ❌ BAD - requires clause inline without body (must have body or use separate line)
record Simple<T> requires T follows Integral

# ❌ BAD - Indented (looks like a block)
entity Processor<T>
    requires T follows Container:
    var items: List<T>

# ❌ BAD - Multiple constraints on one line (too long, unreadable)
entity Widget<T> requires T follows Drawable, Clickable, Serializable:
    var component: T

# ❌ BAD - Using colon instead of 'follows' keyword
entity Processor<T> requires T: Container:
    var items: T

# ❌ BAD - Using colon instead of 'is' keyword
record ValueBox<T> requires T is record:
    var value: T

# ❌ BAD - Colon syntax is not supported
entity Container<T: Comparable>:
    var item: T
```

**Why no indentation?**

- The `requires` clause is a continuation of the type declaration, not a nested block
- Matches C# convention
- Makes constraints easy to scan

**Inline `requires` Rules:**

- **Simple single constraint** can be inline IF the body immediately follows (e.g.,
  `record Foo<T> requires T follows Bar { ... }`)
- **Inline `requires` without body** is NOT allowed - use separate line instead
- **Multiple/combined constraints** must use separate lines for readability

### Long Protocol Lists

For types with many protocols, you can break the `follows` clause across multiple lines with proper indentation:

```razorforge
# ✅ GOOD - Long protocol list broken across lines
entity SuperHero
follows Flyable,
        Invisible,
        Strong,
        LaserShooting {
    pass
}

# Also valid - all on one line if not too long
entity Hero follows Brave, Strong {
    var name: Text
}
```

```suflae
# ✅ GOOD - Long protocol list broken across lines
entity SuperHero
follows Flyable,
        Invisible,
        Strong,
        LaserShooting:
    pass

# Also valid - all on one line if not too long
entity Hero follows Brave, Strong:
    name: Text
```

**When to use this:**

- When the `follows` list would exceed reasonable line length (>80-100 characters)
- When you have 4+ protocols to implement
- To improve readability of complex type declarations

**Indentation rule:**

- Continuation lines are indented to align with the first protocol after `follows`

---

## Type Requirements

### Protocol Constraints (`follows`)

Require type to implement protocols/traits:

```razorforge
routine List<T>.sort()
requires T follows Comparable {
    # Can use Comparable methods on T
}

# Multiple protocols
entity IndexedSet<T>
requires T follows Hashable, Comparable, Serializable {
    var items: Dict<s32, T>
}
```

```suflae
routine List<T>.sort()
requires T follows Comparable:
    # Can use Comparable methods on T

# Multiple protocols
entity IndexedSet<T>
requires T follows Hashable, Comparable, Serializable:
    items: Dict<s32, T>
```

### Type Kind Constraints (`is`)

Constrain generic parameters to specific type categories:

```razorforge
# Value type constraint - T must be a record (stack-allocated)
record ValueContainer<T>
requires T is record {
    value: T
}

# Reference type constraint - T must be an entity (heap-allocated)
entity RefManager<T>
requires T is entity {
    items: List<T>
}

# Resident type constraint - T must be a resident (permanent fixed-size reference)
resident Cache<T>
requires T is resident {
    data: T
}

# Inline syntax also supported
record Wrapper<T is record> {
    inner: T
}

# Usage examples
let value_box = ValueContainer<Point>()      # ✅ OK: Point is record
let value_box = ValueContainer<Player>()     # ❌ ERROR: Player is entity

let ref_mgr = RefManager<Player>()           # ✅ OK: Player is entity
let ref_mgr = RefManager<Point>()            # ❌ ERROR: Point is record

let cache = Cache<Text>()                    # ✅ OK: Text is resident
let cache = Cache<Player>()                  # ❌ ERROR: Player is entity
```

### Const Generic Constraints (`is <type>`)

Constrain const generic parameters (compile-time values) to specific primitive types:

```razorforge
# Const generic with type constraint - N must be uaddr
resident FixedList<T, N>
requires N is uaddr {
    private count: uaddr
    # Compiler allocates N slots of T inline
}

# Multiple const generics
resident FixedGrid<T, Rows, Cols>
requires Rows is uaddr
requires Cols is uaddr {
    # 2D array with compile-time dimensions
}

# Mixing type parameters and const generics
resident FixedDict<K, V, N>
requires K follows Hashable
requires N is uaddr {
    private count: uaddr
    # N slots of (K, V, u8, uaddr) stored inline
}

# Usage examples
let buffer = FixedList<s32, 256>()           # ✅ OK: 256 is compile-time constant
let matrix = FixedGrid<f64, 3, 3>()         # ✅ OK: 3x3 matrix

let cache = FixedDict<Text, s32, 64>()       # ✅ OK: Text follows Hashable, 64 is uaddr
```

```suflae
# Value type constraint - T must be a record (stack-allocated)
record ValueContainer<T>
requires T is record:
    var value: T

# Reference type constraint - T must be an entity (heap-allocated)
entity RefManager<T>
requires T is entity:
    var items: List<T>

# Resident type constraint - T must be a resident (permanent fixed-size reference)
resident Cache<T>
requires T is resident:
    var data: T

# Inline syntax also supported
record Wrapper<T is record>:
    var inner: T

# Const generic with type constraint - N must be uaddr
resident FixedList<T, N>
requires N is uaddr:
    private count: uaddr
    # Compiler allocates N slots of T inline

# Mixing type parameters and const generics
resident FixedDict<K, V, N>
requires K follows Hashable
requires N is uaddr:
    private count: uaddr
    # N slots of (K, V, u8, uaddr) stored inline
```

**When to use type kind constraints:**

- **`is record`**: When you need stack allocation, copy semantics, or want to ensure no heap allocations
- **`is entity`**: When you need polymorphism or reference semantics
- **`is resident`**: When you need fixed-size reference types with permanent lifetime

**When to use const generic constraints:**

- **`is uaddr`** (most common): For compile-time sizes, capacities, and buffer lengths
- **`is s32/u32/etc.`**: When you need specific integer types for const values
- Use const generics when the value must be known at compile time and affects memory layout

### Const Generic Literal Types

Const generics support four literal types:

| Type        | Example                    | Description                 |
|-------------|----------------------------|-----------------------------|
| **Integer** | `256`, `100uaddr`, `42s32` | Compile-time integer values |
| **Boolean** | `true`, `false`            | Compile-time flags          |
| **Letter**  | `','`, `b'\n'`             | Character literals          |
| **Choice**  | `Mode.DEBUG`, `Color.RED`  | Choice (enum) case values   |

```razorforge
# Integer const generic (most common)
resident FixedBuffer<T, N>
requires N is uaddr {
    # N slots allocated at compile time
}
let buf = FixedBuffer<u8, 1024>()

# Boolean const generic (compile-time flag)
record OptionalValidation<T, Validate>
requires Validate is bool {
    value: T
}
let strict = OptionalValidation<Text, true>()
let relaxed = OptionalValidation<Text, false>()

# Letter const generic (delimiter/separator)
record CSVParser<Delim>
requires Delim is letter32 {
    # Parses using compile-time delimiter
}
let csv_parser = CSVParser<','>()
let tsv_parser = CSVParser<'\t'>()

# Choice const generic (configuration)
choice LogLevel:
    DEBUG
    INFO
    WARNING
    ERROR

record Logger<Level>
requires Level is LogLevel {
    # Logging behavior determined at compile time
}
let debug_logger = Logger<LogLevel.DEBUG>()
let prod_logger = Logger<LogLevel.ERROR>()
```

```suflae
# Integer const generic (most common)
resident FixedBuffer<T, N>
requires N is uaddr:
    # N slots allocated at compile time
let buf = FixedBuffer<u8, 1024>()

# Boolean const generic (compile-time flag)
record OptionalValidation<T, Validate>
requires Validate is bool:
    value: T
let strict = OptionalValidation<Text, true>()
let relaxed = OptionalValidation<Text, false>()

# Letter const generic (delimiter/separator)
record CSVParser<Delim>
requires Delim is letter32:
    # Parses using compile-time delimiter
let csv_parser = CSVParser<','>()
let tsv_parser = CSVParser<'\t'>()

# Choice const generic (configuration)
choice LogLevel:
    DEBUG
    INFO
    WARNING
    ERROR

record Logger<Level>
requires Level is LogLevel:
    # Logging behavior determined at compile time
let debug_logger = Logger<LogLevel.DEBUG>()
let prod_logger = Logger<LogLevel.ERROR>()
```

**Note:** Choice const generics require the full qualified name (`ChoiceType.CASE_NAME`), not just the case name.

### Multiple Type Parameters

Each type parameter gets its own `requires` clause:

```razorforge
record Processor<T, U>
requires T follows Container
requires U follows Serializable {
    input: T
    output: U
}

# Mixing different constraint types
record DataPair<K, V>
requires K is record
requires V is entity {
    key: K
    value: V
}

# Mixing type parameters and const generics
resident FixedCache<K, V, Size>
requires K follows Hashable
requires V is entity
requires Size is uaddr {
    entries: FixedDict<K, V, Size>
}

# Multiple const generics
resident Matrix<T, Rows, Cols>
requires T follows Numeric
requires Rows is uaddr
requires Cols is uaddr {
    # Rows × Cols matrix stored inline
}
```

```suflae
entity Processor<T, U>
requires T follows Container
requires U follows Serializable:
    var input: T
    var output: U

# Mixing different constraint types
record DataPair<K, V>
requires K is record
requires V is entity:
    var key: K
    var value: V

# Mixing type parameters and const generics
resident FixedCache<K, V, Size>
requires K follows Hashable
requires V is entity
requires Size is uaddr:
    entries: FixedDict<K, V, Size>

# Multiple const generics
resident Matrix<T, Rows, Cols>
requires T follows Numeric
requires Rows is uaddr
requires Cols is uaddr:
    # Rows × Cols matrix stored inline
```

### Combined Constraints

Multiple constraint types can be combined for the same type parameter:

```razorforge
# Type kind + protocol constraints
record SortableValueList<T>
requires T is record
requires T follows Comparable {
    items: List<T>
}

# Multiple protocol constraints
entity InteractiveWidget<T>
requires T follows Drawable
requires T follows Clickable
requires T follows Serializable {
    component: T
}
```

```suflae
# Type kind + protocol constraints
record SortableValueList<T>
requires T is record
requires T follows Comparable:
    var items: List<T>

# Multiple protocol constraints
entity InteractiveWidget<T>
requires T follows Drawable
requires T follows Clickable
requires T follows Serializable:
    var component: T
```

**Best practices:**

- ✅ Use separate `requires` clauses for better readability
- ❌ Avoid very long combined constraints on one line

```razorforge
# ✅ GOOD - Clear and readable
entity InteractiveWidget<T>
requires T follows Drawable
requires T follows Clickable {
    component: T
}

# ❌ BAD - Too long, hard to read
entity InteractiveWidget<T> requires T follows Drawable, Clickable, Serializable {
    component: T
}
```

## Associated Types

Generic types can have dependent/associated types defined by protocols:

```razorforge
record Processor<T>
requires T follows Container {
    pass
}

# T.Element is an associated type defined by the Container protocol
routine Processor<T>.process(container: T) -> T.Element {
    return container.first()
}
```

```suflae
entity Processor<T>
requires T follows Container:
    pass

# T.Element is an associated type defined by the Container protocol
routine Processor<T>.process(container: T) -> T.Element:
    return container.first()
```

## Generic Methods

Methods can have their own type parameters:

```razorforge
record DataStore {
    pass
}

common routine DataStore.save<T>(item: T)
requires T follows Serializable {
    # Serialize and save
}

common routine DataStore.load!<T>() -> T
requires T follows Serializable {
    # Load and deserialize
}
```

## Type Inference

The compiler infers types requires possible:

```razorforge
let list = List<s32>()  # Explicit
list.push(42)           # T inferred as s32

routine identity<T>(x: T) -> T {
    return x
}

let result = identity(5)  # T inferred as s32
```

## Suflae Specifics

In Suflae, the syntax is similar but follows Suflae conventions:

```suflae
entity SortedContainer<T>
requires T follows Comparable:
    var items: List<T>    
routine SortedContainer<T>.add(item: T):
    items.push(item)
    items.sort()  # Can use because T follows Comparable
```

## Common Generic Types

### Collections

- `List<T>`—Dynamic array
- `Dict<K, V>`—Hash map with key type K, value type V
- `Set<T>`—Unique values

### Result Types

- `Maybe<T>`—May contain value of type T
- `Result<T>`—Success with T or error with E

### Smart Pointers

- `Retained<T>`—Single-threaded reference counted pointer
- `Shared<T, Policy>`—Multi-threaded reference counted pointer
- `Tracked<T>`—Weak reference

## Examples

### Generic Stack Implementation

```razorforge
entity Stack<T> {
    var items: List<T>
}
    
routine Stack<T>.push(item: T) {
    items.push(item)
}

routine Stack<T>.pop!() -> T {
    if items.is_empty() {
        absent
    }
    return items.pop()
}

# Usage
let int_stack = Stack<s32>()
int_stack.push(42)
let value = int_stack.try_pop()  # s32?
```

### Constrained Generic Function

```razorforge
routine sum<T>(values: List<T>) -> T
requires T follows Numeric {
    var total = T.zero()  # Numeric provides zero()
    for value in values {
        total += value  # Numeric provides += operator
    }
    return total
}

# Usage
let numbers = List<f64>([1.5, 2.5, 3.5])
let total = sum(numbers)  # 7.5
```

```suflae
routine sum<T>(values: List<T>) -> T
requires T follows Numeric:
    var total = T.zero()  # Numeric provides zero()
    for value in values:
        total += value  # Numeric provides += operator
    return total

# Usage
let numbers = List<Decimal>([1.5, 2.5, 3.5])
let total = sum(numbers)  # 7.5
```
