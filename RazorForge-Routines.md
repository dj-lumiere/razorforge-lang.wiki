# Routines in RazorForge

## Overview

Routines are the primary unit of computation in RazorForge. They encapsulate behavior and can be defined as standalone
functions, methods on types, or lambdas.

---

## Basic Routine Syntax

```razorforge
routine name(param1: Type1, param2: Type2) -> ReturnType {
    # body
    return value
}
```

### No Return Value

Use `-> Blank` or omit the return type:

```razorforge
routine log_message(msg: Text) -> Blank {
    show_line(msg)
}

# Or omit return type (defaults to Blank)
routine log_message(msg: Text) {
    show_line(msg)
}
```

---

## Methods

Methods are routines associated with a type. **Methods MUST be declared outside the type scope** using
`Type.method_name` syntax:

```razorforge
record Point {
    x: s32
    y: s32
}

# ✅ Correct: Methods declared outside type scope
routine Point.distance_to(you: Point) -> f64 {
    let dx = f64(me.x - you.x)
    let dy = f64(me.y - you.y)
    return (dx * dx + dy * dy).sqrt()
}

routine Point.abs() -> f64 {
    return (f64(me.x) ** 2 + f64(me.y) ** 2).sqrt()
}
```

**❌ In-scope methods are BANNED:**

```razorforge
# ❌ Compile Error: Methods cannot be declared inside type scope
record Point {
    x: s32
    y: s32

    routine distance_to(you: Point) -> f64 {  # ❌ NOT ALLOWED
        # ...
    }
}
```

**Rationale:**

1. **Consistency** - One syntax for all methods (internal and extensions)
2. **Multi-file organization** - Methods can be split across files naturally
3. **No distinction** - Extension methods and "internal" methods declared identically
4. **Cleaner** - Type definitions show data structure clearly, methods are separate
5. **Simpler** - One way to declare methods, no confusion

### The `me` Keyword

Inside a method, `me` refers to the instance the method is called on:

```razorforge
routine Point.is_origin() -> bool {
    return me.x == 0 and me.y == 0
}

# Usage
let p = Point(x: 0, y: 0)
p.is_origin()  # true
```

### Extension Methods

In RazorForge, most types (entity, resident, record) are **open by default**, meaning you can add methods to any type
from anywhere using the same `Type.method_name` syntax:

```razorforge
# In your own module, extend a type from another module
import Collections/List

# Add a new method to List<T> - no special keyword needed
routine List.second!<T>() -> T {
    return me[1]
}

# Now you can use it
let items = List<s32>()
items.push(10)
items.push(20)
let val = items.second!()  # Returns 20
```

This works because there's no distinction between "internal" and "extension" methods – all methods are declared the same
way with `Type.method_name()`.

#### Extension Methods in Separate Files

You can organize extension methods in separate files while keeping them in the same namespace as the type. This enables
clean separation of concerns:

```razorforge
# File: stdlib/Collections/List.rf
namespace Collections

entity List<T> {
    # Core implementation...
}
```

```razorforge
# File: stdlib/Collections/List.Algorithms.rf (separate file!)
namespace Collections  # SAME namespace - this is key!

# Extension methods for List<T>
routine List.sort<T>()
where T follows Comparable {
    # Sorting algorithm
}

routine List.reverse<T>() {
    # Reversal algorithm
}
```

**Key Rules for Extension Methods in Separate Files:**

1. **Same namespace required** – Extension methods MUST use the same namespace as the type they extend to access
   local fields
2. **No import needed** - When you `import Collections/List`, all methods in the `Collections` namespace are available
3. **Access restrictions** – Extension methods in separate files cannot access private fields of the type
4. **Organization** - Organize by functionality: core vs algorithms vs conversions vs utilities

**Benefits:**

- **Separation of concerns** - Core implementation separate from algorithms/utilities
- **Maintainability** - Easier to find and modify specific functionality
- **Compilation units** - Can compile extension methods separately
- **Team workflow** - Different developers can work on different aspects
- **Reduce file size** - Keep individual files manageable

**Example Usage:**

```razorforge
# User code - just import the module/type
import Collections/List

routine process() {
    let items = List<s32>()
    items.push(3)
    items.push(1)
    items.push(2)

    # All these methods work, regardless of which file they're defined in
    items.sort()            # From List.Algorithms.rf
    items.reverse()         # From List.Algorithms.rf
    let s = items.to_set()  # From List.Conversions.rf
}
```

**Privacy Rules**: Extension methods follow the standard access modifier rules (
see [Access Modifiers](Access-Modifiers.md)):

- ✅ **Same file** - Can access `private`, `family`, `internal`, and `public` members
- ✅ **Same module, different file** - Can access `internal` and `public` members
- ❌ **Different module** - Can only access `public` members

---

## Routine Variants

### Regular Routine

Standard routine declaration:

```razorforge
routine calculate(a: s32, b: s32) -> s32 {
    return a + b
}
```

### Common Routine (Entity-level Static)

`common routine` defines a routine at the entity level (like static methods):

```razorforge
entity Counter {
    var count: s32 = 0
}

common routine Counter.create() -> Counter {
    return Counter(count: 0)
}

# Usage
let c = Counter.create()  # Called on type, not instance
```

### Suspended Routine (Async)

`suspended routine` marks an asynchronous routine:

```razorforge
suspended routine fetch_data(url: Text) -> Text {
    let response = waitfor http.get(url)
    return response.body
}

suspended routine start() {
    let data = waitfor fetch_data("https://api.example.com")
    show(data)
}
```

---

## Crashable Routines (`!` Suffix)

The `!` suffix indicates a routine that has the potential to crash. This opens the `throw` and `absent` keywords:

```razorforge
routine divide!(a: s32, b: s32) -> s32 {
    if b == 0 {
        throw DivisionByZeroError()
    }
    return a // b
}

routine get_user!(id: u64) -> User {
    unless database.has(id) {
        absent  # Value not found
    }
    return database.get(id)
}
```

### Compiler-Generated Variants

Based on what keywords a `!` routine uses, the compiler generates safe variants:

| Contains             | Generated Variants                |
|----------------------|-----------------------------------|
| `absent` only        | `try_` (Maybe)                    |
| `throw` only         | `try_` (Maybe), `check_` (Result) |
| `throw` AND `absent` | `try_` (Maybe), `find_` (Lookup)  |

```razorforge
# User writes:
routine divide!(a: s32, b: s32) -> s32 {
    if b == 0 {
        throw DivisionByZeroError()
    }
    return a // b
}

# Compiler generates:
# - try_divide(a, b) -> Maybe<s32>
# - check_divide(a, b) -> Result<s32>
```

### `@crash_only` Attribute

Use `@crash_only` to prevent the compiler from generating safe variants:

```razorforge
@crash_only
routine internal_divide!(a: s32, b: s32) -> s32 {
    if b == 0 {
        throw DivisionByZeroError()
    }
    return a // b
}
# No try_/check_/find_ variants generated
```

This is useful for internal operations where you don't want to expose safe variants.

---

## Parameters

### Required Parameters

```razorforge
routine greet(name: Text, age: s32) {
    show(f"Hello {name}, you are {age}")
}
```

### Default Parameters

```razorforge
routine greet(name: Text, greeting: Text = "Hello") {
    show(f"{greeting}, {name}!")
}

# Usage
greet("Alice")                    # "Hello, Alice!"
greet("Bob", greeting: "Hi")      # "Hi, Bob!"
```

### Named Arguments

Use `name: value` syntax to pass arguments by name:

```razorforge
routine create_rect(width: s32, height: s32, x: s32 = 0, y: s32 = 0) -> Rect {
    return Rect(width, height, x, y)
}

# Usage with named arguments
let r = create_rect(width: 100, height: 50, y: 10)
```

### Varargs (Variable Arguments)

RazorForge supports varargs with specific rules:

**Key Rules:**

- Varargs parameter **MUST be FIRST** in the parameter list
- Only **ONE varargs** parameter per routine
- Varargs are **positional** (passed without names)
- All other parameters **MUST be named** when calling

```razorforge
# Varargs parameter is first, followed by named parameters
routine format_list(values...: s32, separator: ValueText<letter32, 8> = ", ") -> Text {
    let result = ""
    for value, index in values.enumerate() {
        if index > 0 {
            result = result + separator.to_text()
        }
        result = result + value.to_text()
    }
    return result
}

# ✅ Correct usage - varargs positional, others named
let output1 = format_list(1, 2, 3, separator: "; ")
let output2 = format_list(10, 20, 30, 40, 50)
let output3 = format_list(100)  # Single vararg value

# ❌ COMPILE ERROR - varargs must be positional
# let bad = format_list(values: [1, 2, 3])  # ERROR

# ❌ COMPILE ERROR - non-varargs must be named
# let bad = format_list(1, 2, 3, ", ")  # ERROR: separator must be named
```

**Varargs with required named parameters:**

```razorforge
routine print_with_prefix(items...: Text, prefix: Text, uppercase: bool = false) {
    for item in items {
        let output = if uppercase then item.to_uppercase() else item
        show(f"{prefix}{output}")
    }
}

# ✅ All calls require named parameters after varargs
print_with_prefix("apple", "banana", "cherry", prefix: "Item: ")
print_with_prefix("hello", "world", prefix: ">> ", uppercase: true)

# ❌ COMPILE ERROR - missing required named parameter
# print_with_prefix("test")  # ERROR: 'prefix' is required
```

**Empty varargs:**

```razorforge
routine log_errors(errors...: Text, severity: ValueText<letter32, 16> = "ERROR") {
    if errors.is_empty() {
        show("No errors")
        return
    }
    for error in errors {
        show(f"[{severity.to_text()}] {error}")
    }
}

# ✅ Can call with zero varargs (just named parameters)
log_errors(severity: "WARNING")

# ✅ Or with varargs
log_errors("Connection failed", "Timeout", severity: "CRITICAL")
```

**Dynamic Varargs (`@erased`)**  
By default, variadic arguments (args...) are Homogeneous. The compiler infers a single type `T`, so all arguments must
match (e.g., all `s32` or all `Text`).

Use the `@erased` annotation to enable Heterogeneous (mixed) arguments. This "erases" the specific types and converts
them into uniform Interface Objects (Fat Pointers) that implement the required Protocol.

Key Benefits:

1. **Mix Types**: Pass `s32`, `Text`, and `f64` in the same call.
2. **Smaller Binary**: Generates one function body instead of cloning code for every type combination.

```razorforge
# @erased: Converts all inputs to 'Erased<Formattable>' handles.
routine log_errors(@erased errors...: Formattable, severity: ValueText<letter32, 16> = "ERROR") {
    for error in errors {
        show(f"[{severity.to_text()}] {error}")
    }
}

# ✅ Can call with zero varargs (just named parameters)
log_errors(severity: "WARNING")

# ✅ Or with varargs
log_errors("ERROR CODE", 404, ':', "Connection failed", "Timeout", severity: "CRITICAL")
```

**Type of varargs parameter:**

The varargs parameter is always a `List<T>` inside the routine:

```razorforge
routine sum_all(numbers...: s32) -> s32 {
    let total = 0
    # numbers is List<s32>
    for num in numbers {
        total += num
    }
    return total
}

let result = sum_all(1, 2, 3, 4, 5)  # Output: 15
```

---

## Generic Routines

### Basic Generics

```razorforge
routine identity<T>(value: T) -> T {
    return value
}

routine swap<T>(a: T, b: T) -> (T, T) {
    return (b, a)
}

# Usage
let x = identity<s32>(42)
let (a, b) = swap<Text>("first", "second")
```

### Generic Constraints

Use `where` clause to constrain generic types:

```razorforge
routine max<T>(a: T, b: T) -> T where T follows Comparable {
    return if a > b then a else b
}

routine process<T>(data: T) where T: record {
    # T must be a record type
}

routine convert<T, U>(value: T) -> U where T from U {
    # T must inherit from U
}
```

### Constraint Types

| Constraint  | Syntax                    | Meaning               |
|-------------|---------------------------|-----------------------|
| Protocol    | `T follows Protocol`      | T implements Protocol |
| Kind        | `T: record` / `T: entity` | T is a specific kind  |
| Inheritance | `T from Base`             | T inherits from Base  |

---

## Lambda Expressions

### Arrow Syntax

```razorforge
# Single parameter (parentheses optional)
let double = x => x * 2
let square = (x) => x * x  # Can use parentheses if preferred

# Multiple parameters (parentheses required)
let add = (a, b) => a + b

# No parameters (parentheses required)
let get_value = () => 42
```

### Lambda with Type Annotations

```razorforge
let typed_add: Routine<(s32, s32), s32> = (a, b) => a + b
```

### Restriction: Single Expression Only

**Important**: Lambdas in RazorForge are restricted to **single expressions only**. Multiline lambdas are not allowed.

```razorforge
# ✅ OK: Single expression
let double = x => x * 2
let add = (a, b) => a + b

# ❌ BANNED: Multiline lambda
let process = (data) => {
    let result = transform(data)
    validate(result)
    result
}

# ✅ OK: Use a named routine instead
routine process(data: Data) -> Data {
    let result = transform(data)
    validate(result)
    return result
}
```

**Rationale**: Multiline lambdas add complexity without clear benefits over named functions.

### Lambdas as Parameters

```razorforge
routine Iterator<T>.select<T, U>(transform: Routine<(T), U>) -> Iterator<U> {
    # implementation
}

# Usage
let numbers = [1, 2, 3, 4, 5]
let doubled = numbers.select((x) => 2 * x)
```

---

## External Routines (FFI)

Declare external routines to link with C or other foreign code:

### Basic External

```razorforge
imported routine strlen(s: uaddr) -> uaddr
```

### With Calling Convention

```razorforge
imported("C") routine malloc(size: u64) -> Snatched<u8>
imported("C") routine free(ptr: Snatched<u8>) -> cvoid
```

### Generic External

```razorforge
imported("C") routine generic_alloc<T>(size: u64) -> Snatched<u8> where T: record
imported routine generic_free<T>(ptr: Snatched<u8>) -> cvoid where T: record
```

---

## Special Routines

### Constructor (`__create__`)

Custom constructors for types:

```razorforge
# Failable constructor
routine s64.__create__!(from_text: Text) -> s64 {
    danger! {
        return @native.parse_s64(from_text)
    }
}
```

### Destructor (`__destroy__`)

Cleanup when entity is destroyed:

```razorforge
routine Buffer.__destroy__() {
    danger! {
        @free(me.data)
    }
}
```

### Copy (`copy`)

Custom copy behavior:

```razorforge
routine Buffer.copy(you: Buffer) -> Buffer {
    let new_buffer = Buffer(you.size)
    # Copy data...
    return new_buffer
}
```

### Operator Overloads

```razorforge
routine Point.__add__(you: Point) -> Point {
    return Point(x: me.x + you.x, y: me.y + you.y)
}

routine Point.__neg__() -> Point {
    return Point(x: -me.x, y: -me.y)
}
```

---

## Method-Chain Style Constructors

Constructors can be called using method-chain syntax when they have a single argument or use the `forward` keyword for
the first parameter. This enables more fluent, readable type conversions.

### Single-Argument Constructors

When a constructor has exactly one argument, it can be called as a method on that argument:

```razorforge
# Constructor declaration
routine s32.__create__!(from_text: Text<letter32>) -> s32 {
    # parse text to s32
}

# Traditional call syntax
let x = s32!("42")

# Method-chain syntax (equivalent)
let x = "42".s32!()
```

### Fluent Conversion Chains

Method-chain constructors enable fluent conversion pipelines. Remember: chain length > 1 means each element on its own
line:

```razorforge
# Chain multiple conversions - each on its own line
let result = "42"
    .s32!()
    .f64!()

# Complex transformation chain
let processed = raw_input
    .trim()
    .s32!()
    .abs()
    .f64!()

# Single element - no need to break
let parsed = "42".s32!()
```

### Benefits

- **Readability**: `value.TargetType!()` reads more naturally than `TargetType!(value)`
- **Chainability**: Enables fluent conversion pipelines
- **Consistency**: Aligns with other method-chain operations in RazorForge

See [RazorForge Code Style - Method Chain Indentation](RazorForge-Code-Style.md#method-chain-indentation) for full
chaining guidelines.

---

## Routine Attributes

### `@crash_only`

Prevents generation of safe variants for `!` routines:

```razorforge
@crash_only
routine internal_op!(value: s32) -> s32 {
    if value < 0 {
        throw ValueError("negative")
    }
    return value
}
```

### `@erased`

Enables dynamic dispatch for a routine. By default, RazorForge uses static dispatch (monomorphization) for all generic
routines. The `@erased` attribute opts into type erasure and dynamic dispatch via vtables:

```razorforge
routine process<T>(@erased item: T)
where T follows Printable {
    item.print()
}

# Can be called with different types at runtime via function pointer
let items: List<Printable> = [TextItem("hello"), NumberItem(42)]
for item in items {
    process(item)  # Dynamic dispatch
}
```

**When to use `@erased`:**

- Heterogeneous collections (`List<Protocol>`)
- Plugin systems where types aren't known at compile time
- Reducing binary size by avoiding monomorphization bloat

**Trade-offs:**

| Aspect      | Static (default)            | Dynamic (`@erased`)      |
|-------------|-----------------------------|--------------------------|
| Performance | Faster (inlined)            | Slower (vtable lookup)   |
| Binary size | Larger (copies per type)    | Smaller (single impl)    |
| Flexibility | Types known at compile time | Runtime type flexibility |

---

## Return Statements

### Explicit Return

```razorforge
routine add(a: s32, b: s32) -> s32 {
    return a + b
}
```

### Early Return

```razorforge
routine get_index!(items: List<s32>, target: s32) -> s32 {
    for (index, item) in items.enumerate() {
        if item == target {
            return index
        }
    }
    absent
}
```

### `absent` Return

In `!` routines, use `absent` to indicate "not found":

```razorforge
routine get_item!(index: s32) -> Item {
    unless 0 <= index < me.length {
        absent
    }
    return me.items[index]
}
```

---

## Summary

| Feature           | Syntax                       | Purpose                 |
|-------------------|------------------------------|-------------------------|
| Basic routine     | `routine name() -> T`        | Standard function       |
| Method            | `routine Type.name()`        | Instance method         |
| Extension method  | `routine Type.name()`        | Add method to any type  |
| `me` keyword      | `me.field`                   | Reference to instance   |
| Common routine    | `common routine Type.name()` | Entity-level static     |
| Suspended routine | `suspended routine name()`   | Async function          |
| Crashable         | `routine name!()`            | Can throw/absent        |
| Generic           | `routine name<T>()`          | Type parameter          |
| Constraint        | `where T follows P`          | Generic constraint      |
| Lambda            | `x => x * 2`                 | Anonymous function      |
| External          | `imported routine name()`    | FFI declaration         |
| Constructor       | `__create__`                 | Custom construction     |
| Method-chain ctor | `"42".s32!()`                | Fluent constructor call |
| Destructor        | `__destroy__`                | Cleanup on destroy      |
| Operator          | `__add__`, `__eq__`, etc.    | Operator overload       |

## See Also

- [Pattern Matching](Pattern-Matching.md) - `!` routines and error handling patterns
- [RazorForge Error Handling](RazorForge-Error-Handling.md) - Maybe, Result, Lookup types
- [Generics](Generics.md) - Generic programming in depth
- [RazorForge Protocols](RazorForge-Protocols.md) - Protocol definitions
- [Suflae Routines](Suflae-Routines.md) - Suflae syntax comparison
