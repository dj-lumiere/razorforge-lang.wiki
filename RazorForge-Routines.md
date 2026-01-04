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
    show(msg)
}

# Or omit return type (defaults to Blank)
routine log_message(msg: Text) {
    show(msg)
}
```

### No Nested Routines

**Nested routine definitions are banned.** Routines can only be declared at module level or as methods on types.

```razorforge
# ❌ BANNED: Nested routine inside another routine
routine outer() {
    routine inner() {  # CE: Nested routines not allowed
        # ...
    }
}

# ✅ OK: Use module-level private routines instead
private routine helper(x: S32) -> S32 {
    return x * 2
}

public routine process(data: List<S32>) -> List<S32> {
    return data.select(x => helper(x)).List()
}
```

**Rationale:**

- Simpler scoping rules - no nested scope chains
- Lambda captures are clear (only from immediate routine scope)
- Encourages explicit data flow through parameters
- Use lambdas for simple inline functions, private routines for complex helpers

### Organizing Helper Routines

Since nested routines and multiline lambdas are both banned, use these patterns for helper functions:

| Need                     | Solution                                  |
|--------------------------|-------------------------------------------|
| Simple one-liner         | Lambda: `let f = x => x * 2`              |
| Reusable type operation  | Extension method: `routine List<T>.sum()` |
| Complex one-off helper   | Private module routine                    |
| Group of related helpers | Separate file in same namespace           |

**Extension methods** are for operations that conceptually belong to the type:

```razorforge
# ✅ Good extension method - belongs on List
routine List<T>.sum() -> T requires T follows Addable { ... }

# ❌ Bad extension method - too specific, pollutes List's API
routine List<S32>.calculate_quarterly_tax() -> S32 { ... }
```

**Private module routines** are for implementation details:

```razorforge
# Helper specific to this module's logic
private routine calculate_tax_for_region(items: List<S32>, region: S32) -> S32 {
    var total = 0
    for item in items {
        if item > 0 {
            total += item * get_rate(region)
        }
    }
    return total
}

public routine generate_report(data: List<S32>) {
    let tax = calculate_tax_for_region(data, 5)
    # ...
}
```

**Namespace organization** for related helpers:

```
MyFeature/
├── Report.rf           # public API
├── ReportHelpers.rf    # private/internal helper routines
└── Report.Formatting.rf # extension methods for formatting
```

---

## Methods

Methods are routines associated with a type. **Methods MUST be declared outside the type scope** using
`Type.method_name` syntax:

```razorforge
record Point {
    x: S32
    y: S32
}

# ✅ Correct: Methods declared outside type scope
routine Point.distance_to(you: Point) -> F64 {
    let dx = F64(me.x - you.x)
    let dy = F64(me.y - you.y)
    return (dx * dx + dy * dy).sqrt()
}

routine Point.abs() -> F64 {
    return (F64(me.x) ** 2 + F64(me.y) ** 2).sqrt()
}
```

**❌ In-scope methods are BANNED:**

```razorforge
# ❌ Compile Error: Methods cannot be declared inside type scope
record Point {
    x: S32
    y: S32

    routine distance_to(you: Point) -> F64 {  # ❌ NOT ALLOWED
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
routine Point.is_origin() -> Bool {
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
let items = List<S32>()
items.add_last(10)
items.add_last(20)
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
requires T follows Comparable {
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
    let items = List<S32>()
    items.add_last(3)
    items.add_last(1)
    items.add_last(2)

    # All these methods work, regardless of which file they're defined in
    items.sort()            # From List.Algorithms.rf
    items.reverse()         # From List.Algorithms.rf
    let s = items.to_set()  # From List.Conversions.rf
}
```

**Privacy Rules**: Extension methods follow the standard access modifier rules (
see [Access Modifiers](RazorForge-Access-Modifiers.md)):

- ✅ **Same file** - Can access `private`, `internal`, and `public` members
- ✅ **Same module, different file** - Can access `internal` and `public` members
- ❌ **Different module** - Can only access `public` members

---

## Routine Variants

### Regular Routine

Standard routine declaration:

```razorforge
routine calculate(a: S32, b: S32) -> S32 {
    return a + b
}
```

### Common Routine (Type-level Static)

`common routine` defines a routine at the type level (like static methods). These have no `me` receiver and are called
on the type itself.

**Types that support `common` routines:**

| Type       | Supports `common`? | Common Use Cases                          |
|------------|--------------------|-------------------------------------------|
| `entity`   | ✅ YES              | Factory methods, singletons               |
| `record`   | ✅ YES              | Factory methods, parsing, constants       |
| `resident` | ✅ YES              | Factory methods, configurations           |
| `choice`   | ✅ YES              | Parsing, utilities                        |
| `mutant`   | ✅ YES              | Utility functions (in `danger!` blocks)   |
| `variant`  | ❌ NO               | No routines allowed (unpacking tool only) |

```razorforge
entity Counter {
    var count: S32 = 0
}

common routine Counter.create() -> Counter {
    return Counter(count: 0)
}

# Usage
let c = Counter.create()  # Called on type, not instance
```

**Examples on other types:**

```razorforge
# Record with common routine
record Point {
    x: F64
    y: F64
}

common routine Point.origin() -> Point {
    return Point(x: 0.0, y: 0.0)
}

# Choice with common routine
choice HttpMethod {
    GET
    POST
    PUT
    DELETE
}

common routine HttpMethod.parse!(text: Text) -> HttpMethod {
    when text {
        "GET" => return HttpMethod.GET
        "POST" => return HttpMethod.POST
        "PUT" => return HttpMethod.PUT
        "DELETE" => return HttpMethod.DELETE
        else => throw ParseError(message: f"Unknown method: {text}")
    }
}

# Usage
let origin = Point.origin()
let method = HttpMethod.parse!("GET")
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

### Generator Routine (`generate` keyword)

Any routine using the `generate` keyword becomes a generator. The return type must be `Sequence<T>`.

```razorforge
routine fibonacci() -> Sequence<S32> {
    var a = 0
    var b = 1
    loop {
        generate a
        (a, b) = (b, a + b)
    }
}

for num in fibonacci() {
    if num > 100 {
        break
    }
    show(num)  # 0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89
}
```

**Generators are pure iteration machines**, not closures. They have strict limitations:

| Feature            | Allowed                                       |
|--------------------|-----------------------------------------------|
| `generate` keyword | ✅ Yields values to caller                     |
| Infinite loops     | ✅ Allowed (fibonacci example)                 |
| Captures (`given`) | ❌ Not allowed - pass state as parameters      |
| Delegation         | ❌ No `generate from seq` - use explicit loops |
| Bidirectional      | ❌ No `send()` equivalent - one-way only       |

#### Correct: Pass State as Parameters

```razorforge
routine count_from(start: S32) -> Sequence<S32> {
    var n = start
    loop {
        generate n
        n += 1
    }
}

for i in count_from(10) {
    if i > 15 {
        break
    }
    show(i)  # 10, 11, 12, 13, 14, 15
}
```

#### Correct: Explicit Loops for Flattening

```razorforge
routine flatten(lists: List<List<S32>>) -> Sequence<S32> {
    for list in lists {
        for item in list {
            generate item
        }
    }
}
```

#### Generator Rules

| Rule                      | Behavior                                                 |
|---------------------------|----------------------------------------------------------|
| **Return type**           | Must be `Sequence<T>` (CE otherwise)                     |
| **Mixed return/generate** | `return`, `throw`, or `absent` ends iteration            |
| **Nested lambdas**        | `generate` only valid at generator level, not in lambdas |
| **State storage**         | Heap-allocated coroutine frame                           |
| **Error handling**        | Iteration stops, runtime error propagates to caller      |
| **Cleanup**               | Token system prevents holding resources across yields    |

#### Why No Captures?

Generators don't support `given` captures because they are pure iteration machines, not closures. If you need external
state, pass it as parameters. This keeps generators simple and predictable.

```razorforge
# ❌ Not allowed - no captures
# routine bad() -> Sequence<S32> {
#     let start = get_start()
#     () given start => ...
# }

# ✅ Pass state as parameter
routine good(start: S32) -> Sequence<S32> {
    var n = start
    loop { generate n; n += 1 }
}
```

#### Cleanup and Resources

Generators cannot hold resources across yields because the token system prevents it:

- `Viewed<T>`, `Hijacked<T>`, etc. are scope-bound tokens
- Tokens cannot escape their block
- So generators naturally can't yield while holding a resource

```razorforge
# ❌ This pattern is impossible - file token can't survive across generate
# routine read_lines(file: File) -> Sequence<Text> {
#     viewing file as f {
#         for line in f.lines() {
#             generate line  # CE: token would escape scope
#         }
#     }
# }

# ✅ Correct - materialize inside scope, then generate
routine read_lines(path: Text) -> List<Text> {
    using path.open_file!() as file {
        return file.lines().List()  # Materialize inside scope
    }
}
```

---

## Crashable Routines (`!` Suffix)

The `!` suffix indicates a routine that has the potential to crash. This opens the `throw` and `absent` keywords:

```razorforge
routine divide!(a: S32, b: S32) -> S32 {
    if b == 0 {
        throw DivisionByZeroError()
    }
    return a // b
}

routine get_user!(id: U64) -> User {
    unless database.has(id) {
        absent  # Value not found
    }
    return database.get(id)
}
```

### Compiler-Generated Variants

Based on what keywords a `!` routine uses, the compiler generates safe variants:

| Contains             | Generated Variants                 |
|----------------------|------------------------------------|
| `absent` only        | `try_` (Maybe)                     |
| `throw` only         | `try_` (Maybe), `check_` (Result)  |
| `throw` AND `absent` | `try_` (Maybe), `lookup_` (Lookup) |

```razorforge
# User writes:
routine divide!(a: S32, b: S32) -> S32 {
    if b == 0 {
        throw DivisionByZeroError()
    }
    return a // b
}

# Compiler generates:
# - try_divide(a, b) -> Maybe<S32>
# - check_divide(a, b) -> Result<S32>
```

### `@crash_only` Attribute

Use `@crash_only` to prevent the compiler from generating safe variants:

```razorforge
@crash_only
routine internal_divide!(a: S32, b: S32) -> S32 {
    if b == 0 {
        throw DivisionByZeroError()
    }
    return a // b
}
# No try_/check_/lookup_ variants generated
```

This is useful for internal operations where you don't want to expose safe variants.

---

## Parameters

### Required Parameters

```razorforge
routine greet(name: Text, age: S32) {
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
routine create_rect(width: S32, height: S32, x: S32 = 0, y: S32 = 0) -> Rect {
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
routine format_list(values...: S32, separator: ValueText<8> = ", ") -> Text {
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
let output1 = format_list(1, 2, 3, separator: "; ")   # 1; 2; 3
let output2 = format_list(10, 20, 30, 40, 50)         # 10, 20, 30, 40, 50
# Single vararg value
let output3 = format_list(100)                        # 100            

# ❌ COMPILE ERROR - varargs must be positional
# let bad = format_list(values: [1, 2, 3])  # ERROR

# ❌ COMPILE ERROR - non-varargs must be named
# let bad = format_list(1, 2, 3, ", ")  # ERROR: separator must be named
```

**Varargs with required named parameters:**

```razorforge
routine print_with_prefix(items...: Text, prefix: Text, uppercase: Bool = false) {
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
routine log_errors(errors...: Text, severity: ValueText<16> = "ERROR") {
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
match (e.g., all `S32` or all `Text`).

Use the `@erased` annotation to enable Heterogeneous (mixed) arguments. This "erases" the specific types and converts
them into uniform Interface Objects (Fat Pointers) that implement the required Protocol.

Key Benefits:

1. **Mix Types**: Pass `S32`, `Text`, and `F64` in the same call.
2. **Smaller Binary**: Generates one function body instead of cloning code for every type combination.

```razorforge
# @erased: Converts all inputs to 'Erased<Formattable>' handles.
routine log_errors(@erased errors...: Formattable, severity: ValueText<16> = "ERROR") {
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
routine sum_all(numbers...: S32) -> S32 {
    let total = 0
    # numbers is List<S32>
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
let x = identity<S32>(42)
let (a, b) = swap<Text>("first", "second")
```

### Generic Constraints

Use `requires` clause to constrain generic types:

```razorforge
routine max<T>(a: T, b: T) -> T
requires T follows Comparable {
    return if a > b then a else b
}

routine process<T>(data: T)
requires T is record {
    # T must be a record type
}
```

### Constraint Types

| Constraint | Syntax                        | Meaning               |
|------------|-------------------------------|-----------------------|
| Protocol   | `T follows Protocol`          | T implements Protocol |
| Kind       | `T is record` / `T is entity` | T is a specific kind  |

---

## Lambda Expressions

Lambdas are anonymous, single-expression functions using the `=>` arrow syntax.

### Arrow Syntax

```razorforge
# Single parameter (parentheses optional)
let double = x => x * 2
let square = (x) => x * x

# Multiple parameters (parentheses required)
let add = (a, b) => a + b

# No parameters (parentheses required)
let get_value = () => 42
```

### Type Inference and Annotations

Lambda parameter types are inferred from context. You can also specify them explicitly:

```razorforge
# Fully inferred (from context like Seqtools)
list.select(x => x * 2)

# Explicit parameter types
let multiply = (x: S32, y: S32) => x * y

# Full type annotation on variable (last type is return type)
let multiply: Routine<S32, S32, S64> = (x, y) => S64(x) * S64(y)

# Return type is ALWAYS inferred from the expression
# There is no syntax for explicit return type on the lambda itself
```

### Capture Semantics

Lambdas can capture variables from their enclosing scope using the `given` keyword. Captures are **explicit and required
**.

#### Capture Syntax

```razorforge
# (params) given (captures) => expr
(x, y) given (data, threshold) => x.value > threshold and y.check(data)

# Single param, single capture - parentheses optional
x given threshold => x > threshold

# No captures - 'given' omitted
x => x * 2
(x, y) => x + y
```

#### Syntax Variations

| Scenario                     | Syntax                        |
|------------------------------|-------------------------------|
| No captures                  | `x => expr`                   |
| Single param, single capture | `x given y => expr`           |
| Multi params, single capture | `(x, y) given z => expr`      |
| Single param, multi captures | `x given (y, z) => expr`      |
| Multi params, multi captures | `(x, y) given (a, b) => expr` |

#### Capture Rules

| Rule         | Description                                                 |
|--------------|-------------------------------------------------------------|
| **Required** | Must declare captures with `given`, otherwise compile error |
| **By name**  | Captures use the same name from enclosing scope             |
| **Storage**  | Compiler decides: records copied, handles by reference      |

```razorforge
let threshold = 100              # S32 (record)
let data = MyData().share()      # Shared<MyData>

# ✅ Correct
let f = x given (threshold, data) => x.value > threshold and x.check(data)
# threshold: copied into lambda (value type)
# data: reference captured, refcount++ (handle type)

# ❌ CE: 'data' used but not declared as capture
let bad = x => x.check(data)

# ✅ Comparison chaining
let in_range = x given (min, max) => min <= x < max
```

#### What Can Be Captured

**Can capture:**

- `Shared<T>` - Reference-counted handle (by reference)
- `Shared<T, Policy>` - Thread-safe handle (by reference)
- `Tracked<T>` - Weak reference (by reference)
- `Tracked<T, Policy>` - Thread-safe weak reference (by reference)
- `Snatched<T>` - Raw pointer (by reference)
- Value types (`record`, `variant`, `choice`) - Copied by value

**Cannot capture:**

- Raw `entity` or `resident` - Would violate ownership
- `Viewed<T>`, `Hijacked<T>` - Scope-bound tokens
- `Seized<T>`, `Inspected<T>` - Scope-bound MT tokens

```razorforge
# ❌ CE: Cannot capture raw entity
let entity = MyEntity()
let bad = x given entity => x.process(entity)  # Compile error

# ✅ OK: Share it first
let shared = entity.share()
let good = x given shared => x.process(shared)
```

### What Lambdas Don't Support

| Feature                | Supported | Alternative                  |
|------------------------|-----------|------------------------------|
| Multi-statement body   | ❌ No      | Use named routine            |
| Trailing lambda syntax | ❌ No      | Use `fn(x => ...)`           |
| Method references      | ❌ No      | Use `x => x.method()`        |
| Recursive lambdas      | ❌ No      | Use named routine            |
| Explicit return type   | ❌ No      | Use variable type annotation |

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
routine Sequence<T>.select<T, U>(transform: Routine<T, U>) -> Sequence<U> {
    # implementation
}

# Usage
let numbers = [1, 2, 3, 4, 5]
let doubled = numbers.select((x) => 2 * x)
```

---

## The Routine Type

The `Routine` type represents first-class functions (lambdas, function references). The syntax uses generic parameters
where
**the last type parameter is always the return type**, and all preceding parameters are the input types:

| Syntax                     | Meaning                           |
|----------------------------|-----------------------------------|
| `Routine<Blank>`           | zero params, returns Blank        |
| `Routine<S32>`             | zero params, returns S32          |
| `Routine<S32, Blank>`      | one S32 param, returns Blank      |
| `Routine<S32, S32>`        | one S32 param, returns S32        |
| `Routine<S32, S32, S32>`   | two S32 params, returns S32       |
| `Routine<Text, S32, Bool>` | Text and S32 params, returns Bool |

```razorforge
# A routine that takes two S32 and returns S32
let add: Routine<S32, S32, S32> = (a, b) => a + b

# A routine that takes no params and returns S32
let get_value: Routine<S32> = () => 42

# A routine that takes S32 and returns nothing
let log_number: Routine<S32, Blank> = (n) => show(n)
```

### Why No Tuple Syntax?

You might expect `Routine<(S32, S32), S32>` to group parameters, but RazorForge intentionally has **no tuple types**.

**Rationale:**

1. **Tuples lack named fields** - `(42, "hello", true)` is unclear; what does each position mean?
2. **Records are better** - For grouping values, define a record with named fields
3. **Refactoring safety** - Named fields catch errors when you reorder; tuples silently break
4. **Self-documentation** - `point.x` is clearer than `point.0`

For "multiple returns", define a named record:

```razorforge
record DivisionResult {
    quotient: S32
    remainder: S32
}

routine divmod(a: S32, b: S32) -> DivisionResult {
    return DivisionResult(quotient: a // b, remainder: a % b)
}
```

---

## External Routines (FFI)

Declare external routines to link with C or other foreign code:

### Basic External

```razorforge
imported routine strlen(s: UAddr) -> UAddr
```

### With Calling Convention

```razorforge
imported("C") routine malloc(size: U64) -> Snatched<Byte>
imported("C") routine free(ptr: Snatched<Byte>) -> CVoid
```

### Generic External

```razorforge
imported("C") routine generic_alloc<T>(size: U64) -> Snatched<Byte>
requires T is record

imported routine generic_free<T>(ptr: Snatched<Byte>) -> CVoid
requires T is record
```

---

## Special Routines

### Constructor (`__create__`)

Custom constructors for types:

```razorforge
# Failable constructor
routine S64.__create__!(from_text: Text) -> S64 {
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
        @native.free(me.data)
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

Constructors can be called using method-chain syntax when they have **exactly one argument**. This enables fluent,
readable type conversions.

**Exceptions (NOT chainable):**

- Multi-argument constructors - use traditional call syntax
- `common` routines - no receiver (`me`), must use `Type.method()` syntax

### Single-Argument Constructors

When a constructor has exactly one argument, it can be called as a method on that argument:

```razorforge
# Constructor declaration
routine S32.__create__!(from_text: Text) -> S32 {
    # parse text to S32
}

# Traditional call syntax
let x = S32!("42")

# Method-chain syntax (equivalent)
let x = "42".S32!()
```

### Fluent Conversion Chains

Method-chain constructors enable fluent conversion pipelines. Remember: chain length > 1 means each element on its own
line:

```razorforge
# Chain multiple conversions - each on its own line
let result = "42"
    .S32!()
    .F64!()

# Complex transformation chain
let processed = raw_input
    .trim()
    .S32!()
    .abs()
    .F64!()

# Single element - no need to break
let parsed = "42".S32!()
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
routine internal_op!(value: S32) -> S32 {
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
requires T follows Printable {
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
routine add(a: S32, b: S32) -> S32 {
    return a + b
}
```

### Early Return

```razorforge
routine get_index!(items: List<S32>, target: S32) -> S32 {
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
routine get_item!(index: S32) -> Item {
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
| Generator routine | `generate` keyword           | Lazy sequence producer  |
| Crashable         | `routine name!()`            | Can throw/absent        |
| Generic           | `routine name<T>()`          | Type parameter          |
| Constraint        | `requires T follows P`       | Generic constraint      |
| Lambda            | `x => x * 2`                 | Anonymous function      |
| External          | `imported routine name()`    | FFI declaration         |
| Constructor       | `__create__`                 | Custom construction     |
| Method-chain ctor | `"42".S32!()`                | Fluent constructor call |
| Destructor        | `__destroy__`                | Cleanup on destroy      |
| Operator          | `__add__`, `__eq__`, etc.    | Operator overload       |

## See Also

- [Pattern Matching](RazorForge-Pattern-Matching.md) - `!` routines and error handling patterns
- [RazorForge Error Handling](RazorForge-Error-Handling.md) - Maybe, Result, Lookup types
- [Generics](RazorForge-Generics.md) - Generic programming in depth
- [RazorForge Protocols](RazorForge-Protocols.md) - Protocol definitions
- [Suflae Routines](Suflae-Routines.md) - Suflae syntax comparison
