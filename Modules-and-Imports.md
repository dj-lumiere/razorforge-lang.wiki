# Modules and Imports

## Overview

RazorForge and Suflae organize code into modules and namespaces. The module system allows code reuse and logical
organization while controlling visibility and name resolution.

---

## Design Principles

1. **Search Order**: `builtin/` → project root → external packages

2. **Unqualified Access**: After import, use types directly (e.g., `List<s32>` not `Collections.List<s32>`)

3. **Explicit Dependencies**: Transitive imports are not visible - you must explicitly import each dependency

4. **Name Collision Handling**: Compiler error when two imports expose the same symbol name (must use alias)

5. **Eager Loading**: All imports (including transitive) are parsed before semantic analysis

6. **Namespace Priority**: `namespace` declaration in file takes priority over folder structure

---

## Import Syntax

### Basic Import

Import a module to access its contents:

```razorforge
import Collections/List
import Text/Text
import memory/DynamicSlice
```

```suflae
import Collections/List
import Text/Text
```

### Import with Alias

Use `as` to import under a different name (required when resolving collisions):

```razorforge
import Collections/List as L
import external/List as ExtList    # Resolve collision with alias

let list1 = L<s32>()
let list2 = ExtList<s32>()
```

### Selective Imports

Import multiple items from the same namespace:

```razorforge
import Collections/{List, Dict, Set}
import ErrorHandling/{Maybe, Result, Lookup}
```

### Import Path Structure

Import paths use `/` as the separator:

```
import namespace/TypeName
```

Examples:

| Import Path                 | Description                          |
|-----------------------------|--------------------------------------|
| `Collections/List`          | List collection                      |
| `Text/Text`                 | Text type                            |
| `memory/DynamicSlice`       | Dynamic slice from memory namespace  |
| `ErrorHandling/Maybe`       | Maybe type from error handling       |
| `ErrorHandling/Result`      | Result type from error handling      |
| `core/Integral`             | Integral protocol                    |

---

## Namespace Declaration

### Declaring a Namespace

Use `namespace` to declare what namespace the current file belongs to:

```razorforge
namespace errors

record RuntimeError follows Crashable {
    message_handle: MessageHandle
}

routine RuntimeError.crash_message() -> Text {
    return @intrinsic.ptr_to_text(me.message_handle.ptr)
}
```

### Namespace vs Folder Structure

By default, the folder structure determines the namespace. However, a `namespace` declaration **overrides** the folder path:

```razorforge
# File: builtin/Collections/List.rf
namespace Collections    # Matches folder - import as Collections/List

# File: builtin/internal/helpers/OldList.rf
namespace Collections    # Override! Import as Collections/OldList, NOT internal/helpers/OldList

# File: builtin/Text/Text.rf
# (no namespace declaration)
# Default: import as Text/Text (folder path)
```

### Key Rule

The **namespace declaration takes priority**. If a file declares `namespace Foo`, then:
- Import path is `Foo/TypeName`
- The physical file location doesn't matter for imports
- The original folder path (`internal/helpers/OldList`) becomes inaccessible

### Namespace Path Structure

Namespace paths use `/` as the separator:

```
namespace module[/submodule]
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

The standard library (builtin) is organized into logical modules:

```
builtin/
├── core/
│   ├── Integral.rf      # Integral protocol for all integers
│   ├── BackIndex.rf     # Backward indexing (^1, ^2, etc.)
│   └── Range.rf         # Range types (a to b, a downto b)
├── Collections/
│   └── List.rf          # List collection
├── Text/
│   ├── Text.rf          # Text type
│   ├── LetterType.rf    # Letter protocol
│   ├── letter8.rf       # UTF-8 code unit
│   ├── letter16.rf      # UTF-16 code unit
│   └── letter32.rf      # UTF-32 codepoint
├── memory/
│   ├── DynamicSlice.rf  # Heap-allocated slice
│   ├── TemporarySlice.rf # Stack-allocated slice
│   └── MemorySize.rf    # Memory size utilities
├── ErrorHandling/
│   ├── Maybe.rf         # Maybe<T> type
│   ├── Result.rf        # Result<T> type
│   └── Lookup.rf        # Lookup<T> type
├── errors/
│   ├── common.rf        # Common error types
│   ├── error.rf         # Error base
│   └── crashable.rf     # Crashable errors
├── NativeDataTypes/
│   ├── s8.rf - s128.rf  # Signed integers
│   ├── u8.rf - u128.rf  # Unsigned integers
│   ├── f16.rf - f128.rf # Floating point
│   ├── d32.rf - d128.rf # Decimal floating point
│   ├── saddr.rf         # Address-sized signed integer
│   └── uaddr.rf         # Address-sized unsigned integer
├── FFI/
│   └── ctypes.rf        # C interop types (cstr, cwstr, cint, etc.)
├── Console.rf           # Console I/O
├── Decimal.rf           # Arbitrary precision decimal
├── Integer.rf           # Arbitrary precision integer
└── Fraction.rf          # Fraction type
```

### Importing Standard Library

```razorforge
# Import collections
import Collections/List

# Import text types
import Text/Text
import Text/letter8

# Import error handling
import ErrorHandling/Maybe
import ErrorHandling/Result

# Import memory types
import memory/DynamicSlice
import memory/TemporarySlice

# Import core protocols
import core/Integral
import core/Range
```

---

## Module Resolution

### Search Order

When resolving imports, the compiler searches in this order:

1. `builtin/` - Standard library
2. Project root - Current project directory
3. External packages (if configured)

The first match wins. This means builtin types cannot be shadowed by project types.

### Namespace Registry

The compiler maintains a namespace registry that maps namespaces to file locations. When a file declares a `namespace`:

1. The file is registered under that namespace
2. The original folder path becomes inaccessible for imports
3. Other files can import using the declared namespace

### Resolution Algorithm

```
For import "Collections/List":

1. Check namespace registry for "Collections/List"
   - If found, use that file

2. For each search path (builtin/, project root, external/):
   a. Look for file at: search_path/Collections/List.rf
   b. If found:
      - Parse the file
      - Check for namespace declaration
      - If namespace declared, register it
      - Return the module

3. If not found in any search path:
   - Compiler error: "Cannot resolve import Collections/List"
```

### File-to-Module Mapping

Each `.rf` (RazorForge) or `.sf` (Suflae) file typically corresponds to one module:

| File Path                      | Namespace Declaration | Import Path          |
|--------------------------------|-----------------------|----------------------|
| `builtin/Collections/List.rf`  | (none)                | `Collections/List`   |
| `builtin/Collections/List.rf`  | `namespace Collections` | `Collections/List` |
| `builtin/internal/OldList.rf`  | `namespace Collections` | `Collections/OldList` |
| `src/MyModule.rf`              | (none)                | `MyModule`           |
| `src/Utils/Helper.rf`          | `namespace Utils`     | `Utils/Helper`       |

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

import Collections/List
import Text/Text

routine main() {
    let items = List<s32>()
    items.push!(1)
    items.push!(2)
    items.push!(3)

    for item in items {
        Console.show_line("Item: {item}")
    }
}
```

### Import with Alias Example

```razorforge
# Resolve name collision using alias
import Collections/List
import third_party/List as TPList

routine main() {
    let my_list = List<s32>()           # Uses Collections/List
    let other_list = TPList<s32>()      # Uses third_party/List
}
```

### Namespace Example

```razorforge
# File: builtin/errors/common.rf

namespace errors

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

### Transitive Import Example

```razorforge
# File: builtin/Collections/List.rf
import memory/DynamicSlice    # List uses DynamicSlice internally

entity List<T> {
    private data: DynamicSlice
    # ...
}

# File: my_app/main.rf
import Collections/List

routine main() {
    let list = List<s32>()    # Works - List is imported

    # let slice = DynamicSlice()  # ERROR! DynamicSlice not imported
    # Must explicitly import:
    # import memory/DynamicSlice
}
```

---

## Summary

| Feature              | Syntax                           | Purpose                            |
|----------------------|----------------------------------|------------------------------------|
| Basic import         | `import Namespace/Type`          | Import a type                      |
| Import with alias    | `import Namespace/Type as Alias` | Import under different name        |
| Selective imports    | `import Namespace/{A, B, C}`     | Import multiple types              |
| Namespace            | `namespace Name`                 | Declare file's namespace           |
| Qualified name       | `Namespace.routine()`            | Define/call namespaced routine     |
| Type alias           | `define A as B`                  | Create type alias                  |
| Public export        | `public`                         | Make item accessible to importers  |
| Private              | `private`                        | Restrict to current file           |

## Key Rules

1. **Unqualified access** - After import, use types directly: `List<s32>`, not `Collections.List<s32>`
2. **Collision = error** - Two imports with same name → compiler error (must alias)
3. **Explicit deps** - Transitive imports not visible (must import each dependency)
4. **Namespace priority** - `namespace` declaration overrides folder structure
5. **Search order** - `builtin/` → project root → external packages

## See Also

- [RazorForge Routines](RazorForge-Routines.md) - Routine visibility
- [RazorForge Entities](RazorForge-Entities.md) - Entity visibility
- [Standard Libraries](Standard-Libraries.md) - Standard library overview
