# Modules and Imports

## Overview

RazorForge and Suflae organize code into modules and namespaces. The module system allows code reuse and logical
organization while controlling visibility and name resolution.

---

## Import Syntax

### Basic Import

Import a module to access its contents:

```razorforge
import stdlib/core
import Collections/List
import Text/Text
```

```suflae
import system/console/show_line
import Collections/List
```

### Import Path Structure

Import paths use `/` as the separator:

```
import [package/]module[/submodule]
```

Examples:

| Import Path                 | Description                          |
|-----------------------------|--------------------------------------|
| `stdlib/core`               | Core library from stdlib             |
| `Text/Text`                 | Text module                          |
| `Collections/List`          | List collection module               |
| `memory/DynamicSlice`       | Dynamic slice from memory module     |
| `system/console/show_line`  | Specific item from console module    |
| `ErrorHandling/Maybe`       | Maybe type from error handling       |
| `ErrorHandling/Result`      | Result type from error handling      |

---

## Namespace Declaration

### Declaring a Namespace

Use `namespace` to declare what namespace the current file belongs to:

```razorforge
namespace standard/errors

record RuntimeError follows Crashable {
    message_handle: MessageHandle
}

routine RuntimeError.crash_message() -> Text {
    return @intrinsic.ptr_to_text(me.message_handle.ptr)
}
```

### Namespace Path Structure

Namespace paths use `/` as the separator:

```
namespace package/module[/submodule]
```

---

## Namespace-Qualified Names

### Defining Routines in Namespaces

Routines can be defined with namespace-qualified names:

```razorforge
routine Console.print(value: s32) {
    # Implementation
}

routine Math.add(a: s32, b: s32) -> s32 {
    return a + b
}

routine main() -> s32 {
    Console.print(42)
    let result = Math.add(10, 20)
    return result
}
```

---

## Type Aliasing

### `define` Statement

Create type aliases using `define`:

```suflae
define A as B
```

This allows `B` to be used as an alias for type `A`.

---

## Standard Library Structure

The standard library is organized into logical modules:

```
stdlib/
├── core.rf              # Core types and utilities
├── Collections/
│   └── List.rf          # List collection
├── Text/
│   └── Text.rf          # Text type
├── memory/
│   ├── DynamicSlice.rf  # Heap-allocated slice
│   ├── TemporarySlice.rf # Stack-allocated slice
│   └── MemorySize.rf    # Memory size utilities
├── ErrorHandling/
│   ├── Error.rf         # Error type
│   ├── Maybe.rf         # Maybe<T> type
│   └── Result.rf        # Result<T> type
├── errors/
│   ├── common.rf        # Common error types
│   ├── error.rf         # Error base
│   ├── message.rf       # Error messages
│   └── stacktrace.rf    # Stack traces
├── NativeDataTypes/
│   ├── s8.rf - s128.rf  # Signed integers
│   ├── u8.rf - u128.rf  # Unsigned integers
│   ├── f16.rf - f128.rf # Floating point
│   ├── d32.rf - d128.rf # Decimal Floating point
│   ├── saddr.rf         # Address-sized signed integer
│   └── uaddr.rf         # Address-sized unsigned integer
├── Decimal.rf           # Arbitrary precision decimal
├── Integer.rf           # Arbitrary precision integer
└── Fraction.rf          # Fraction type
```

### Importing Standard Library

```razorforge
# Import core module
import stdlib/core

# Import specific types
import ErrorHandling/Maybe
import ErrorHandling/Result
import Collections/List
import Text/Text

# Import memory types
import stdlib/memory/DynamicSlice
import stdlib/memory/TemporarySlice

# Import console utilities
import system/console/show_line
```

---

## Module Resolution

### Search Order

When resolving imports, the compiler searches in this order:

1. Current project directory
2. Standard library paths
3. External package paths (if configured)

### File-to-Module Mapping

Each `.rf` (RazorForge) or `.sf` (Suflae) file typically corresponds to one module. The file path relative to the
source root determines the module path:

| File Path                    | Module Path              |
|------------------------------|--------------------------|
| `src/MyModule.rf`            | `MyModule`               |
| `src/Utils/Helper.rf`        | `Utils/Helper`           |
| `stdlib/Collections/List.rf` | `Collections/List`       |

---

## Visibility and Exports

### Public Exports

Items declared as `public` are accessible when the module is imported:

```razorforge
# In MyModule.rf
public record Point {
    public x: s32
    public y: s32
}

public routine create_point(x: s32, y: s32) -> Point {
    return Point(x: x, y: y)
}

# Private helper (not exported)
private routine internal_validate(p: Point) -> bool {
    return p.x >= 0 and p.y >= 0
}
```

### Default Visibility

- Top-level declarations default to `public`
- Record/entity fields default to `private`
- Methods follow their explicit visibility

---

## Circular Dependencies

Circular imports are generally not allowed. If module A imports module B, module B cannot import module A directly.

**Solutions:**

1. **Extract common code**: Move shared types to a third module
2. **Forward declarations**: Use forward declarations for types
3. **Restructure**: Reorganize code to break the cycle

---

## Examples

### Complete Import Example

```razorforge
# File: my_app/main.rf

import stdlib/core
import Collections/List
import Text/Text
import system/console/show_line

routine main() -> s32 {
    let items = List<s32>()
    items.push(1)
    items.push(2)
    items.push(3)

    for item in items {
        show_line(f"Item: {item}")
    }

    return 0
}
```

### Namespace Example

```razorforge
# File: stdlib/errors/common.rf

namespace standard/errors

record DivisionByZeroError follows Crashable {
    message_handle: MessageHandle
}

routine DivisionByZeroError.crash_message() -> Text {
    return @intrinsic.ptr_to_text(me.message_handle.ptr)
}

record IntegerOverflowError follows Crashable {
    message_handle: MessageHandle
}

routine IntegerOverflowError.crash_message() -> Text {
    return @intrinsic.ptr_to_text(me.message_handle.ptr)
}
```

---

## Summary

| Feature           | Syntax                        | Purpose                        |
|-------------------|-------------------------------|--------------------------------|
| Import module     | `import path/module`          | Access module contents         |
| Namespace         | `namespace path/name`         | Declare module namespace       |
| Qualified name    | `Namespace.routine()`         | Define/call namespaced routine |
| Type alias        | `define A as B`               | Create type alias              |
| Public export     | `public`                      | Make item accessible           |
| Private           | `private`                     | Restrict to current module     |

## See Also

- [RazorForge Routines](RazorForge-Routines.md) - Routine visibility
- [RazorForge Entities](RazorForge-Entities.md) - Entity visibility
- [Standard Libraries](Standard-Libraries.md) - Standard library overview
