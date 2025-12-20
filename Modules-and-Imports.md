# Modules and Imports

## Overview

RazorForge and Suflae organize code into modules and namespaces. The module system allows code reuse and logical
organization while controlling visibility and name resolution.

---

## Design Principles

1. **Search Order**: standard library → project root → external packages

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

| Import Path            | Description                         |
|------------------------|-------------------------------------|
| `Collections/List`     | List collection                     |
| `Text/Text`            | Text type                           |
| `memory/DynamicSlice`  | Dynamic slice from memory namespace |
| `ErrorHandling/Maybe`  | Maybe type from error handling      |
| `ErrorHandling/Result` | Result type from error handling     |
| `core/Integral`        | Integral protocol                   |

---

## Namespace Declaration

### Namespace-as-a-Module (NaaM) System

RazorForge/Suflae uses a **Namespace-as-a-Module** approach where:

1. **Each file is a module** - Every `.rf` file is a self-contained module
2. **Namespace = Module identity** - The namespace determines how the module is imported
3. **File path = Default namespace** - If no explicit namespace is declared, the file path becomes the namespace
4. **One namespace per file** - Each file has exactly one namespace (implicit or explicit)

### Implicit Namespaces (Automatic)

If a file **does not** declare an explicit namespace, the compiler automatically assigns a namespace based on the
file's location relative to the stdlib or project root:

```razorforge
# File: stdlib/Console.rf
# No namespace declaration - namespace is implicitly "Console"

routine Console.show(text: Text<letter8>) {
    # Implementation
}

# Import: import Console
```

```razorforge
# File: stdlib/NativeDataTypes/s64.rf
namespace Core

record s64 {
    value: LlvmNativeS64
}

# Import: import Core (although it would be automatically imported)
```

```razorforge
# File: myproject/Utils/Helper.rf
# No namespace declaration - namespace is implicitly "Utils/Helper"

routine Helper.do_something() {
    # Implementation
}

# Import: import Utils/Helper
```

**Implicit Namespace Rules:**

- Namespace path = file path relative to stdlib root or project root
- Path separators (`\` or `/`) become namespace separators (`/`)
- File extension (`.rf`) is removed
- Example: `stdlib/Text/Text.rf` → namespace `stdlib/Text/Text`

### Explicit Namespaces (Override)

Use `namespace` to declare an explicit namespace that **overrides** the file path. The namespace declaration must appear
at the top of the file, before imports. This is a **file-scoped namespace** - all declarations in the file belong to
this namespace.

```razorforge
# File: stdlib/errors/common.rf
namespace errors    # Explicit namespace (matches folder)

import Text/Text

record RuntimeError follows Crashable {
    message_handle: Snatched<Text<letter32>
}

routine RuntimeError.crash_message() -> Text {
    return @intrinsic.ptr_to_text(me.message_handle.ptr)
}

# Import: import errors/RuntimeError
```

```razorforge
# File: stdlib/internal/helpers/OldList.rf
namespace Collections    # Override! Import as Collections/OldList

record OldList<T> {
    # ...
}

# Import: import Collections/OldList
# NOT: import internal/helpers/OldList
```

### Namespace Priority Rule

The **explicit namespace declaration takes absolute priority** over file path:

| File Path                     | Namespace Declaration   | Actual Namespace | Import Path               |
|-------------------------------|-------------------------|------------------|---------------------------|
| `stdlib/Console.rf`           | (none)                  | `Console`        | `import Console`          |
| `stdlib/Collections/List.rf`  | `namespace Collections` | `Collections`    | `import Collections/List` |
| `myproject/src/Utils/Math.rf` | (none)                  | `src/Utils/Math` | `import src/Utils/Math`   |
| `myproject/src/Utils/Math.rf` | `namespace Math`        | `Math`           | `import Math/Math`        |

**Key Insights:**

- **No namespace** = file path determines namespace (clean, predictable)
- **With namespace** = declared namespace determines namespace (allows custom organization)
- **Import path** always uses the namespace, not the file path

### Namespace Path Structure

Namespace paths use `/` as the separator:

```
namespace module[/submodule]
```

---

## Namespace-Qualified Names

### Defining Routines in Namespaces

When a file declares a namespace, all routines in that file are automatically part of that namespace. You write the
function names with the namespace prefix to indicate they belong to that namespace:

```razorforge
# File: stdlib/Console.rf
namespace Console

routine Console.show(value: Text<letter8>) {
    # Implementation
}

routine Console.show_line(value: Text<letter8>) {
    # Implementation
}
```

You can then call these functions:

```razorforge
# File: main.rf

routine start() {
    show("Hello, World!")  # @prelude - no import/qualification needed
    exit!(0)
}
```

**Note**: The namespace prefix in the routine definition (`Console.show`) distinguishes namespace routines from type
methods (`s64.add`). The compiler uses the namespace declaration to determine which is which.

For non-@prelude items from the namespace, you would need to import and can optionally qualify:

```razorforge
# File: main.rf
import Console  # For non-@prelude items

routine start() {
    show("Hello")  # @prelude - works without import
    Console.set_color(Red)  # Non-@prelude - needs import, optional qualification
}
```

---

## The `core` Prelude Namespace

The `core` namespace is **automatically loaded** in every file without requiring an import statement. It contains
fundamental types that are essential for programming.

**What's in core differs between RazorForge and Suflae** based on their design philosophies:

- **RazorForge Core** - Low-level primitives for systems programming (s64, u64, DynamicSlice, cstr, etc.)
- **Suflae Core** - High-level abstractions for application programming (Integer, Text, Console, List, etc.)

**See the language-specific core documentation:**

- [RazorForge-Core.md](RazorForge-Core.md) - RazorForge's core prelude contents and philosophy
- [Suflae-Core.md](Suflae-Core.md) - Suflae's core prelude contents and philosophy

### The `@prelude` Attribute

Individual routines and types can be marked with `@prelude` to make them available **without import and without
namespace qualification**:

```razorforge
# In stdlib/Console.rf
namespace Console

@prelude
routine Console.show(value: Text) {
    # Implementation
}

@prelude
routine Console.get_line() -> Text {
    # Implementation
}

# Not in prelude - requires import
routine Console.set_color(color: Color) {
    # Implementation
}
```

```razorforge
# In user code - @prelude items work without import or qualification
routine start() {
    show("Hello!")              # ✅ @prelude - no import, no Console. prefix
    let name = get_line()       # ✅ @prelude - call directly

    # set_color(Red)            # ❌ ERROR - not @prelude, needs import
}
```

**Even if you import Console, @prelude items are still called WITHOUT the namespace prefix:**

```razorforge
import Console  # For non-@prelude items

routine start() {
    show("Hello!")           # @prelude - still no Console. prefix
    Console.set_color(Red)   # Non-@prelude - needs import, should use prefix

    # Or call without prefix after import (unqualified):
    set_color(Red)           # Also works after import
}
```

**Example - Core types vs @prelude routines:**

```razorforge
# RazorForge - core contains low-level types
routine start() {
    let x: s64 = 42              # ✅ core type - always available
    let m: Maybe<u32> = None     # ✅ core type - always available

    show("Hello!")               # ✅ @prelude routine - no import needed
    let input = get_line()       # ✅ @prelude routine - no import needed
}
```

```suflae
# Suflae - core contains high-level types
routine start():
    let x: Integer = 42          # ✅ core type - always available
    let m: Maybe<Integer> = None # ✅ core type - always available

    show("Hello!")               # ✅ @prelude routine - no import needed
    let input = get_line()       # ✅ @prelude routine - no import needed
```

**Key distinction:**

- **Core types** (s64, Maybe, Integer, etc.) - Always available, no import needed
- **@prelude routines** (show, get_line, etc.) - Available without qualification, no namespace prefix needed
- **Non-prelude items** - Require import and may need qualification

---

## Type Aliasing

### `define` Statement

Create type aliases using `define`:

```suflae
define A as B
```

This allows `B` to be used as an alias for type `A`.

---

## Importing Non-Core Standard Library

The `core` prelude is always available. For other stdlib types, import them explicitly:

```razorforge
# RazorForge - These require imports
import Console
import Text/Text
import Collections/List
```

```suflae
# Suflae - Some are in core, some need imports
# Console, Text, List are in core - no import needed!
import SomeOtherModule  # Only non-core types need imports
```

**What requires imports depends on the language:**

- See [RazorForge-Core.md](RazorForge-Core.md) for RazorForge's core vs non-core types
- See [Suflae-Core.md](Suflae-Core.md) for Suflae's core vs non-core types

---

## Module Resolution

### Standard Library Search Paths

The compiler searches for the standard library (`stdlib/`) in multiple locations to support different use cases:

1. **Explicit `--stdlib` flag** (highest priority)
    - `razorforge myfile.rf --stdlib /path/to/stdlib`
    - Useful for testing or custom stdlib locations

2. **Same directory as source file**
    - If compiling `playground/main.rf`, looks for `playground/stdlib/`
    - Allows project-local stdlib overrides for testing

3. **Compiler installation directory**
    - Looks for `stdlib/` relative to the compiler binary location
    - Default location for system-wide installation

4. **Environment variable `RAZORFORGE_STDLIB`**
    - Set `RAZORFORGE_STDLIB=/path/to/stdlib`
    - Useful for development or custom setups

**Example:**

```bash
# Compiling playground/main.rf searches in order:
# 1. (if --stdlib provided) → explicit path
# 2. playground/stdlib/
# 3. <compiler-dir>/stdlib/
# 4. $RAZORFORGE_STDLIB/
```

### Import Search Order

When resolving imports, the compiler searches in this order:

1. **Standard library** (`stdlib/`) - Found via stdlib search paths above
2. **Project root** - Current project directory (relative to source file)
3. **External packages** (if configured)

The first match wins. This means stdlib types cannot be shadowed by project types.

### Namespace Registry

The compiler maintains a namespace registry that maps namespaces to file locations:

**For explicit namespaces:**

1. The file is registered under the declared namespace
2. The original folder path becomes inaccessible for imports
3. Other files import using the declared namespace

**For implicit namespaces:**

1. The file path (relative to stdlib/project root) becomes the namespace
2. The file is registered under this implicit namespace
3. Import path matches the file path exactly

### Resolution Algorithm

```
For import "Collections/List":

1. Check namespace registry for "Collections/List"
   - If found (already loaded), use that file

2. For each search path (stdlib/, project root, external/):
   a. Look for file at: search_path/Collections/List.rf
   b. If found:
      - Parse the file
      - Check for explicit namespace declaration:
        * If namespace declared → register under declared namespace
        * If no namespace → register under implicit namespace (file path)
      - Return the module

3. If not found in any search path:
   - Compiler error: "Failed to import module 'Collections/List': Module not found"
```

**Example Resolution:**

```razorforge
import Console            # Resolves to stdlib/Console.rf (implicit namespace: "Console")
import Collections/List   # Resolves to stdlib/Collections/List.rf (implicit: "Collections/List")
import Text/Text          # Resolves to stdlib/Text/Text.rf (implicit: "Text/Text")
```

**With explicit namespace override:**

```razorforge
# File: stdlib/internal/console_impl.rf
namespace Console  # Override: import as "Console", not "internal/console_impl"

import Console  # Resolves to stdlib/internal/console_impl.rf (explicit namespace: "Console")
```

### File-to-Module Mapping

Each `.rf` (RazorForge) or `.sf` (Suflae) file typically corresponds to one module:

| File Path                     | Namespace Declaration   | Import Path           |
|-------------------------------|-------------------------|-----------------------|
| `builtin/Collections/List.rf` | (none)                  | `Collections/List`    |
| `builtin/Collections/List.rf` | `namespace Collections` | `Collections/List`    |
| `builtin/internal/OldList.rf` | `namespace Collections` | `Collections/OldList` |
| `src/MyModule.rf`             | (none)                  | `MyModule`            |
| `src/Utils/Helper.rf`         | `namespace Utils`       | `Utils/Helper`        |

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

routine start() {
    let items = List<s32>()
    items.push!(1)
    items.push!(2)
    items.push!(3)

    for item in items {
        show_line("Item: {item}")
    }
}
```

### Import with Alias Example

```razorforge
# Resolve name collision using alias
import Collections/List
import third_party/List as TPList

routine start() {
    let my_list = List<s32>()           # Uses Collections/List
    let other_list = TPList<s32>()      # Uses third_party/List
}
```

### Namespace Example

```razorforge
# File: builtin/errors/common.rf

namespace errors

record DivisionByZeroError follows Crashable {
    message_handle: Snatched<Text<letter32>
}

routine DivisionByZeroError.crash_message() -> Text {
    return @intrinsic.ptr_to_text(me.message_handle.ptr)
}

record IntegerOverflowError follows Crashable {
    message_handle: Snatched<Text<letter32>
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
    private var data: DynamicSlice
    # ...
}

# File: my_app/main.rf
import Collections/List

routine start() {
    let list = List<s32>()    # Works - List is imported

    # let slice = DynamicSlice()  # ERROR! DynamicSlice not imported
    # Must explicitly import:
    # import memory/DynamicSlice
}
```

---

## Summary

| Feature           | Syntax                           | Purpose                                   |
|-------------------|----------------------------------|-------------------------------------------|
| Basic import      | `import Namespace/Type`          | Import a type                             |
| Import with alias | `import Namespace/Type as Alias` | Import under different name               |
| Selective imports | `import Namespace/{A, B, C}`     | Import multiple types                     |
| Namespace         | `namespace Name`                 | Declare file's namespace                  |
| Qualified name    | `Namespace.routine()`            | Define/call namespaced routine            |
| Prelude attribute | `@prelude`                       | Make item available without qualification |
| Type alias        | `define A as B`                  | Create type alias                         |
| Public export     | `public`                         | Make item accessible to importers         |
| Private           | `private`                        | Restrict to current file                  |

## Import Placement

### Imports Must Be at Top of File

Import statements **must** appear at the top of the file, following this structure:

```razorforge
# File structure (RazorForge)
namespace MyNamespace   # 1. Namespace declaration (optional, must be first)

import A/B              # 2. Imports (after namespace, before code)
import C/D
import E/{F, G}

# 3. All other declarations (after all imports)
public record Foo { ... }
public routine bar() { ... }
```

```suflae
# File structure (Suflae)
namespace MyNamespace   # 1. Namespace declaration (optional, must be first)

import A/B              # 2. Imports (after namespace, before code)
import C/D
import E/{F, G}

# 3. All other declarations (after all imports)
public record Foo:
    ...

public routine bar():
    ...
```

### Why This Restriction?

This prevents the **Static Initialization Order Fiasco** and provides other benefits:

1. **Prevents Static Initialization Order Fiasco**
    - In C++, global variables across files can initialize in undefined order
    - One global depending on another global from a different file = undefined behavior
    - RazorForge/Suflae fix this with:
        - Explicit dependency graph (no transitive visibility)
        - Circular dependencies banned
        - Eager loading in topological order
        - Deterministic initialization sequence

2. **Readability** - All dependencies visible at a glance

3. **Prevents order-dependent bugs** - Can't conditionally import based on runtime state

4. **Eager loading guarantee** - Aligns with design principle of loading all imports before semantic analysis

5. **Simpler compiler** - Don't need to handle imports scattered throughout code

### Example: Static Fiasco in C++

```cpp
// FileA.cpp
extern Config globalConfig;  // from FileB.cpp
Logger globalLogger(globalConfig.logPath);  // UB if globalConfig not initialized!

// FileB.cpp
Config globalConfig("/var/log");  // When does this initialize? Nobody knows!
```

**The Problem:** The order in which files initialize their globals is undefined. If `FileA.cpp` initializes before
`FileB.cpp`, you access uninitialized memory → crash/undefined behavior.

### How RazorForge/Suflae Solve This

**Explicit Acyclic Dependency Graph:**

- Every import is explicit (no transitive visibility)
- Circular imports are banned
- Compiler builds a dependency graph and topologically sorts it
- Initialization follows this deterministic order

**Example:**

```razorforge
# ConfigModule.rf
namespace config

public record Config {
    log_path: Text
}

public preset DEFAULT_CONFIG = Config(log_path: "/var/log")
```

```razorforge
# LoggerModule.rf
namespace logger

import config/Config  # Explicit dependency

public entity Logger {
    config: Config
}

# Compiler guarantees: config module initializes before logger module
public preset GLOBAL_LOGGER = Logger(config: DEFAULT_CONFIG)
```

The compiler ensures `config` module loads and initializes before `logger` module, preventing the static fiasco.

---

## Key Rules

1. **Namespace-as-a-Module (NaaM)** - Each file is a module; namespace = module identity
2. **Implicit namespaces** - No namespace declaration = file path becomes namespace
3. **Explicit overrides** - `namespace` declaration overrides file path
4. **Stdlib search hierarchy** - `--stdlib` flag → source dir → compiler dir → env var
5. **Unqualified access** - After import, use types directly: `List<s32>`, not `Collections.List<s32>`
6. **Collision = error** - Two imports with same name → compiler error (must alias)
7. **Explicit deps** - Transitive imports not visible (must import each dependency)
8. **Import search order** - stdlib → project root → external packages
9. **Import placement** - Imports must appear at the top of the file, after namespace declaration (if any), before any
   other declarations

## See Also

- [RazorForge Routines](RazorForge-Routines.md) - Routine visibility
- [RazorForge Entities](RazorForge-Entities.md) - Entity visibility
- [Standard Libraries](Standard-Libraries.md) - Standard library overview
