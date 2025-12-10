# RazorForge/Suflae Keyword Reference

## Keywords Different from Traditional Languages

| Traditional         | RazorForge/Suflae | Purpose                              |
|---------------------|-------------------|--------------------------------------|
| `function`/`func`   | `routine`         | Function declaration                 |
| `class`             | `entity`          | Reference type (reference on assign) |
| `struct`            | `record`          | Value type (copy on assign)          |
| `enum`              | `choice`          | Enumeration                          |
| `enum` (rust)       | `variant`         | Tagged union (only records)          |
| `union`             | `mutant`          | Untagged union (danger zone only)    |
| `interface`/`trait` | `protocol`        | Interface/trait definition           |
| `self`/`this`       | `me`              | Current instance reference           |
| `Self` (Rust/Swift) | `MyType`          | Type of current instance             |
| `super`/`base`      | `parent`          | Parent class reference               |
| `extends`           | `from`            | Inheritance                          |
| `implements`        | `follows`         | Protocol implementation              |
| `Option<T>` (rust)  | `Maybe<T>`/`T?`   | Nullable                             |
| `static` (class)    | `common`          | Class-level static                   |
| `static` (file)     | `global`          | File-level static                    |
| `const`             | `preset`          | Constant/compile-time value          |
| `switch`/`match`    | `when`            | Pattern matching                     |
| `protected`         | `public(family)`  | Family access modifier               |
| `internal`          | `public(module)`  | Module access modifier               |
| `alias`/`typedef`   | `define`          | Type alias                           |
| `static_assert`     | `requires`        | Compile-time assertion               |
| `assert`            | `verify`          | Runtime assertion                    |
| `yield`             | `generate`        | Generator/iterator yield             |
| `async`             | `suspended`       | Asynchronous function                |
| `await`             | `waitfor`         | Wait for async result                |
| `unsafe`            | `danger`          | Unsafe code block                    |
| `move`              | `usurping`        | Transfer ownership                   |
| `null`              | `None`            | Absence of value                     |
| `void`              | `Blank`           | Absence of value                     |
| `main`              | `start`           | Absence of value                     |

## Memory Allocation Terminology

| Traditional Memory Area | RazorForge Concept | Purpose                                |
|-------------------------|--------------------|----------------------------------------|
| Stack memory            | `temporary`        | Auto-cleanup memory (TemporarySlice)   |
| Heap memory             | `dynamic`          | Manual lifetime control (DynamicSlice) |
| Static/BSS/Data         | `persistent`       | Program-lifetime persistent memory     |

## Keywords Same as Traditional Languages

| Keyword               | Purpose                             |
|-----------------------|-------------------------------------|
| `let`                 | Read-only binding                   |
| `var`                 | Rewritable binding                  |
| `if`/`elseif`/`else`  | Conditional branching               |
| `for`/`while`/`loop`  | Iteration                           |
| `break`               | Loop control                        |
| `return`              | Function return                     |
| `import`              | Module import                       |
| `using`               | Resource management/using statement |
| `as`                  | Type casting/aliasing               |
| `with`                | Context/with statement              |
| `where`               | Constraint clause                   |
| `in`                  | Containment                         |
| `to`/`downto`/`by`    | Range/iteration operators           |
| `and`/`or`/`not`      | Logical operators                   |
| `is`/`isnot`          | Type checking                       |
| `true`/`false`/`none` | Boolean/null literals               |
| `private`/`public`    | Access modifiers                    |
| `external`            | External/foreign function           |
| `pass`                | No-op statement                     |
| `then`                | Conditional then clause             |
| `unless`              | Negative conditional                |

## Compound/Negation Keywords

| Keyword      | Purpose                   |
|--------------|---------------------------|
| `notfrom`    | Not inheriting from       |
| `notin`      | Not in collection         |
| `notfollows` | Not implementing protocol |
