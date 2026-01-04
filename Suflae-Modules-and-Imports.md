# Modules and Imports in Suflae

## Overview

Suflae organizes code into modules and namespaces. The module system allows code reuse and logical organization while
controlling visibility and name resolution.

---

## Design Principles

1. **Search Order**: standard library → project root → external packages

2. **Unqualified Access**: After import, use types directly (e.g., `List<Integer>` not `Collections.List<Integer>`)

3. **Explicit Dependencies**: Transitive imports are not visible - you must explicitly import each dependency

4. **Name Collision Handling**: Compiler error when two imports expose the same symbol name (must use alias)

5. **Eager Loading**: All imports (including transitive) are parsed before semantic analysis

6. **Namespace Priority**: `namespace` declaration in file takes priority over folder structure

---

## Import Syntax

### Basic Import

Import an entire namespace or specific types:

```suflae
import Collections              # Import entire namespace
import Collections.List         # Import specific type
import Text.Text
```

### Import with Alias

Use `as` to import under a different name (required when resolving collisions):

```suflae
import Collections.List as L
import external.List as ExtList    # Resolve collision with alias

let list1 = L<Integer>()
let list2 = ExtList<Integer>()
```

### Selective Imports

Import multiple types from the same namespace using `.[...]`:

```suflae
import Collections.[List, Dict, Set]
import ErrorHandling.[Maybe, Result, Lookup]
```

### Import Path Structure

Import paths use `/` for namespace hierarchy and `.` for type access:

```
import Namespace                    # Import entire namespace
import Namespace.TypeName           # Import specific type
import Namespace.[Type1, Type2]     # Import multiple types
import Outer/Inner.TypeName         # Nested namespace + type
```

Examples:

| Import Statement                  | Description                    |
|-----------------------------------|--------------------------------|
| `import Collections`              | Entire Collections namespace   |
| `import Collections.List`         | List collection                |
| `import Collections.[List, Dict]` | Multiple types                 |
| `import Text.Text`                | Text type                      |
| `import ErrorHandling.Maybe`      | Maybe type from error handling |

### Import Restrictions

**No access modifiers on imports:**

```suflae
# ✅ Valid
import Collections
import Collections.List
import Collections.List as L
import Collections.[List, Dict, Set]

# ❌ Invalid - no access modifiers on imports
public import Collections     # ERROR
private import Collections    # ERROR
```

**No re-exports:**

Imports are local to the file. If module A imports module B, users of module A must still explicitly import B if they
need it:

```suflae
# In utils.sf
import Collections.List

# In main.sf
import utils           # Does NOT give access to List
import Collections.List  # Must import explicitly
```

---

## Namespace Declaration

### Namespace-as-a-Module (NaaM) System

Suflae uses a **Namespace-as-a-Module** approach where:

1. **Each file is a module** - Every `.sf` file is a self-contained module
2. **Namespace = Module identity** - The namespace determines how the module is imported
3. **File path = Default namespace** - If no explicit namespace is declared, the file path becomes the namespace
4. **One namespace per file** - Each file has exactly one namespace (implicit or explicit)

### Implicit Namespaces (Automatic)

If a file **does not** declare an explicit namespace, the compiler automatically assigns a namespace based on the file's
location relative to the stdlib or project root:

```suflae
# File: stdlib/Console.sf
# No namespace declaration - namespace is implicitly "Console"

routine Console.show(text: Text):
    # Implementation

# Import: import Console
```

```suflae
# File: myproject/Utils/Helper.sf
# No namespace declaration - namespace is implicitly "Utils/Helper"

routine Helper.do_something():
    # Implementation

# Import: import Utils.Helper
```

### Explicit Namespaces (Override)

Use `namespace` to declare an explicit namespace that **overrides** the file path:

```suflae
# File: stdlib/errors/common.sf
namespace errors    # Explicit namespace (matches folder)

import Text.Text

entity RuntimeError follows Crashable:
    var message: Text

routine RuntimeError.crash_message() -> Text:
    return me.message

# Import: import errors.RuntimeError
```

```suflae
# File: stdlib/internal/helpers/OldList.sf
namespace Collections    # Override! Import as Collections/OldList

entity OldList<T>:
    # ...

# Import: import Collections.OldList
# NOT: import internal/helpers.OldList
```

### Namespace Priority Rule

The **explicit namespace declaration takes absolute priority** over file path:

| File Path                     | Namespace Declaration   | Actual Namespace | Import Path               |
|-------------------------------|-------------------------|------------------|---------------------------|
| `stdlib/Console.sf`           | (none)                  | `Console`        | `import Console`          |
| `stdlib/Collections/List.sf`  | `namespace Collections` | `Collections`    | `import Collections.List` |
| `myproject/src/Utils/Math.sf` | (none)                  | `src/Utils/Math` | `import src/Utils/Math`   |
| `myproject/src/Utils/Math.sf` | `namespace Math`        | `Math`           | `import Math.Math`        |

---

## Namespace-Qualified Names

### Defining Routines in Namespaces

When a file declares a namespace, all routines in that file are automatically part of that namespace:

```suflae
# File: stdlib/Console.sf
namespace Console

routine Console.show(value: Text):
    # Implementation
```

You can then call these functions:

```suflae
# File: main.sf

routine start():
    show("Hello, World!")  # @prelude - no import/qualification needed
    exit!(0)
```

---

## The `core` Prelude Namespace

The `core` namespace is **automatically loaded** in every file without requiring an import statement. Suflae's core
contains high-level abstractions for application programming:

- **Numeric types**: `Integer` (arbitrary precision), `Decimal` (arbitrary precision)
- **Text**: `Text` (Unicode strings)
- **Collections**: `List<T>`, `Dict<K,V>`, `Set<T>`
- **Control types**: `Maybe<T>`, `Result<T>`
- **Console I/O**: `show()`, `alert()`, `get_line()`
- **Core protocols**: `Numeric`, `Comparable`, `Representable`

See [Suflae-Core.md](Suflae-Core.md) for the complete list.

### The `@prelude` Attribute

Individual routines and types can be marked with `@prelude` to make them available **without import and without
namespace qualification**:

```suflae
# In stdlib/Console.sf
namespace Console

@prelude
routine Console.show(value: Text):
    # Implementation

@prelude
routine Console.get_line() -> Text:
    # Implementation

# Not in prelude - requires import
routine Console.set_color(color: Color):
    # Implementation
```

```suflae
# In user code - @prelude items work without import or qualification
routine start():
    show("Hello!")              # ✅ @prelude - no import, no Console. prefix
    let name = get_line()       # ✅ @prelude - call directly

    # set_color(Red)            # ❌ ERROR - not @prelude, needs import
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

## Module Resolution

### Standard Library Search Paths

The compiler searches for the standard library (`stdlib/`) in multiple locations:

1. **Explicit `--stdlib` flag** (highest priority)
2. **Same directory as source file**
3. **Compiler installation directory**
4. **Environment variable `SUFLAE_STDLIB`**

### Import Search Order

When resolving imports, the compiler searches in this order:

1. **Standard library** (`stdlib/`)
2. **Project root** - Current project directory
3. **External packages** (if configured)

---

## Visibility and Exports

### Public Exports

Items declared as `public` are accessible when the module is imported:

```suflae
# In MyModule.sf
public record Point:
    public x: Integer
    public y: Integer

public routine create_point(x: Integer, y: Integer) -> Point:
    return Point(x: x, y: y)

# Private helper (not exported)
private routine internal_validate(p: Point) -> Bool:
    return p.x >= 0 and p.y >= 0
```

### Default Visibility

- Top-level declarations default to `public`
- Record/entity fields default to `private`
- Methods follow their explicit visibility

---

## Import Placement

Import statements **must** appear at the top of the file:

```suflae
# File structure
namespace MyNamespace   # 1. Namespace declaration (optional, must be first)

import A.B              # 2. Imports (after namespace, before code)
import C.D
import E.[F, G]

# 3. All other declarations (after all imports)
public record Foo:
    ...

public routine bar():
    ...
```

### Why This Restriction?

1. **Prevents Static Initialization Order Fiasco** - Deterministic initialization order
2. **Readability** - All dependencies visible at a glance
3. **Prevents order-dependent bugs** - Can't conditionally import based on runtime state
4. **Eager loading guarantee** - All imports loaded before semantic analysis

---

## Examples

### Complete Import Example

```suflae
# File: my_app/main.sf

import Collections.List
import Text.Text

routine start():
    let items = List<Integer>()
    items.add_last(1)
    items.add_last(2)
    items.add_last(3)

    for item in items:
        show(f"Item: {item}")
```

### Import with Alias Example

```suflae
# Resolve name collision using alias
import Collections.List
import third_party.List as TPList

routine start():
    let my_list = List<Integer>()           # Uses Collections.List
    let other_list = TPList<Integer>()      # Uses third_party.List
```

### Namespace Example

```suflae
# File: builtin/errors/common.sf

namespace errors

entity DivisionByZeroError follows Crashable:
    var message: Text

routine DivisionByZeroError.crash_message() -> Text:
    return me.message
```

---

## Summary

| Feature           | Syntax                           | Purpose                                   |
|-------------------|----------------------------------|-------------------------------------------|
| Import namespace  | `import Namespace`               | Import entire namespace                   |
| Import type       | `import Namespace.Type`          | Import a specific type                    |
| Selective imports | `import Namespace.[A, B, C]`     | Import multiple types                     |
| Import with alias | `import Namespace.Type as Alias` | Import under different name               |
| Namespace         | `namespace Name`                 | Declare file's namespace                  |
| Qualified name    | `Namespace.routine()`            | Define/call namespaced routine            |
| Prelude attribute | `@prelude`                       | Make item available without qualification |
| Type alias        | `define A as B`                  | Create type alias                         |
| Public export     | `public`                         | Make item accessible to importers         |
| Private           | `private`                        | Restrict to current file                  |

## See Also

- [Suflae Core](Suflae-Core.md) - Core prelude types
- [Suflae Routines](Suflae-Routines.md) - Routine visibility
- [Suflae Entities](Suflae-Entities.md) - Entity visibility
- [RazorForge Modules and Imports](RazorForge-Modules-and-Imports.md) - RazorForge version
