# Access Modifiers

## Overview

RazorForge and Suflae provide a precise four-level access control system with fine-grained getter/setter control. Access
modifiers control who can access fields, methods, and types.

**Key Design Choice:** Methods are **public by default** to encourage clear, discoverable APIs. Fields are **private by
default** to encourage encapsulation.

---

## The Four Access Levels

| Modifier   | Scope                       | Description                                                          | Available For                                  |
|------------|-----------------------------|----------------------------------------------------------------------|------------------------------------------------|
| `private`  | File-only                   | Accessible only within the declaring file                            | All types                                      |
| `family`   | Inheritor declaration files | Accessible in declaring file and any file that declares an inheritor | **entity only** (disabled for record/resident) |
| `internal` | Module-wide                 | Accessible within the same namespace/module                          | All types                                      |
| `public`   | Everywhere                  | Accessible from any module                                           | All types                                      |

**Access Hierarchy:** `private` < `family` < `internal` < `public`

**Important:** `family` is **DISABLED** for `record` and `resident` types. Only `entity` (which supports inheritance)
can use `family` access. Using `family` on a record or resident is a compile error.

---

## File-Scoped Access

### `private` - File-Only Access

The tightest level of encapsulation. Only code in the **same file** can access private members.

```razorforge
# File: stdlib/Collections/List.rf
namespace Collections

public entity List<T> {
    private var buffer: pointer       # Implementation detail
    private var version: u32          # Modification counter
    internal var count: uaddr   # Visible to module
    public var capacity: uaddr         # Public API
}

# ✅ OK: Same file
routine List.internal_resize<T>() {
    me.buffer = allocate(new_size)    # Can access private
    me.version += 1u32   # Can access private
}
```

```razorforge
# File: stdlib/Collections/List.Algorithms.rf (DIFFERENT file, SAME module)
namespace Collections

# ❌ CE: Different file
routine List.sort<T>() {
    me.buffer   # ❌ Compile Error: 'buffer' is private (file-only)
    me.version  # ❌ Compile Error: 'version' is private (file-only)
    me.count    # ✅ OK: internal accessible in same module
    me.capacity  # ✅ OK: public
}
```

**Use Cases for `private`:**

- Implementation details that should never leak
- Internal invariants (counters, caches, buffers)
- Preventing accidental misuse even within the same module

---

### `family` - Protected Access (Inheritor Declaration Files)

**Available for:** `entity` only (compile error on `record`/`resident`)

Accessible in the **declaring file** and in any **file that declares an inheritor**. This is similar to "protected" in
other languages, but scoped to inheritor declarations rather than usage.

```razorforge
# File: stdlib/Graphics/Shape.rf
namespace Graphics

public entity Shape {
    family var bounds: Rect   # Accessible to inheritors
    private var id: u64       # Not accessible to inheritors
    public var name: Text      # Public API
}
```

```razorforge
# File: stdlib/Graphics/Circle.rf
public entity Circle from Shape {
    # inherits from Shape
}

routine Circle.calculate_area() -> f64 {
    # ✅ OK: Inheritor in declaring file can access family member
    let width = me.bounds.width
    return (width / 2.0) * (width / 2.0) * 3.14159
}

routine Circle.set_id(id: u64) {
    me.id = id  # ❌ CE: private, not accessible even to inheritors
}
```

```razorforge
# File: myapp/custom_shapes.rf (DIFFERENT file, declares inheritor)
import Graphics/Shape

public entity CustomShape from Shape {
    # inherits from Shape
}

routine CustomShape.custom_method() {
    # ✅ OK: This file DECLARES an inheritor of Shape
    me.bounds  # ✅ Accessible in inheritor declaration file
    me.name     # ✅ OK: public
}
```

```razorforge
# File: myapp/drawing.rf (DIFFERENT file, just USES Shape)
import Graphics/Shape

routine draw_shape(shape: Shape) {
    # ❌ CE: This file doesn't declare an inheritor, just uses Shape
    shape.bounds  # ❌ Compile Error: Not in an inheritor declaration file
    shape.name     # ✅ OK: public
}

# ❌ CE: Cannot use 'family' on record
record Point {
    family x: s32  # ❌ Compile Error: 'family' is only valid for entity
    y: s32
}
```

**Key Rules:**

1. **Declaration-scoped** - Accessible in the base type's file AND any file that declares an inheritor
2. **Not usage-scoped** - Just using/receiving the type doesn't grant access, only declaring an inheritor does
3. **Cross-file inheritance support** - Enables protected members for inheritors in different modules

**Use Cases for `family`:**

- Shared implementation details for type hierarchies
- Protected helpers accessible to all inheritors regardless of location
- Template method pattern across multiple inheritor files
- Only available for `entity` types that support inheritance

---

## Module-Scoped Access

### `internal` - Module-Wide Access

Accessible to all files within the **same namespace/module**. This enables multi-file organization while maintaining
encapsulation boundaries.

```razorforge
# File: stdlib/Collections/List.rf
namespace Collections

public entity List<T> {
    private var buffer: pointer         # File-only
    internal var count: uaddr     # Module-wide
    internal var capacity: uaddr  # Module-wide
    public var length: uaddr             # Public API
}
```

```razorforge
# File: stdlib/Collections/List.Algorithms.rf (SAME module)
namespace Collections  # ✅ SAME namespace

public routine List.sort<T>()
where T follows Comparable {
    # ✅ OK: Same module (Collections)
    if me.count <= 1uaddr {
        return
    }

    # Can access internal members
    quick_sort(me.buffer, 0uaddr, me.count - 1uaddr)
}

public routine List.reverse<T>() {
    # ✅ OK: Same module
    let half = me.count / 2uaddr
    # ...
}
```

```razorforge
# File: myapp/main.rf (DIFFERENT module)
import Collections/List

routine process() {
    let items = List<s32>()

    items.count    # ❌ CE: internal not accessible outside Collections
    items.capacity # ❌ CE: internal not accessible outside Collections
    items.length    # ✅ OK: public API
}
```

**Module = Namespace:**

- A module is defined by its namespace declaration
- All files with `namespace Collections` are part of the same module
- Extension methods in the same namespace can access `internal` members

**Use Cases for `internal`:**

- Multi-file implementation of complex types
- Separating core implementation from algorithms/utilities
- Module-internal helpers and state
- Team workflow: different files, same abstraction

---

## Global Access

### `public` - Everywhere

Accessible from any module without restrictions. This is your public API.

```razorforge
# File: stdlib/Collections/List.rf
namespace Collections

public entity List<T> {
    public var capacity: uaddr
}

routine List<T>.push(value: T) {
    # Public method (public by default)
}

routine List<T>.__getitem__!(index: uaddr) -> T {
    # Public crashable method (public by default)
}
```

```razorforge
# File: myapp/main.rf
import Collections/List

routine start() {
    let items = List<s32>()
    items.push(42)           # ✅ OK: public method
    items.capacity           # ✅ OK: public field
    let val = items.get!(0)  # ✅ OK: public crashable method
}
```

**Use Cases for `public`:**

- Public API for library users
- Exported types and functions
- Cross-module interfaces

---

## Access Modifier Table

### For Fields

| Context                                  | `private` | `family` | `internal` | `public` |
|------------------------------------------|-----------|----------|------------|----------|
| Same file (base type)                    | ✅ Yes     | ✅ Yes    | ✅ Yes      | ✅ Yes    |
| Same file, inheritor                     | ❌ No      | ✅ Yes    | ✅ Yes      | ✅ Yes    |
| Different file (declares inheritor)      | ❌ No      | ✅ Yes    | See module | ✅ Yes    |
| Same module, different file (no inherit) | ❌ No      | ❌ No     | ✅ Yes      | ✅ Yes    |
| Different module (declares inheritor)    | ❌ No      | ✅ Yes    | ❌ No       | ✅ Yes    |
| Different module (no inherit)            | ❌ No      | ❌ No     | ❌ No       | ✅ Yes    |

### For Methods

Same rules apply to methods as to fields.

**Important:** `family` is only valid for `entity` types. Using `family` on `record` or `resident` is a compile error.

### For Types

| Context          | `private` | `internal` | `public` |
|------------------|-----------|------------|----------|
| Same file        | ✅ Yes     | ✅ Yes      | ✅ Yes    |
| Same module      | ❌ No      | ✅ Yes      | ✅ Yes    |
| Different module | ❌ No      | ❌ No       | ✅ Yes    |

**Note:** `family` doesn't apply to types themselves, only to members. Types can only use `private`, `internal`, or
`public`.

---

## Extension Methods and Access

Extension methods follow the same access rules based on their namespace:

```razorforge
# File: stdlib/Collections/List.rf
namespace Collections

public entity List<T> {
    private var buffer: pointer
    internal var count: uaddr
    public var capacity: uaddr
}
```

```razorforge
# File: stdlib/Collections/List.Extensions.rf
namespace Collections  # ✅ SAME module

# Extension method in same module
public routine List.custom_operation<T>() {
    me.buffer   # ❌ CE: private is file-only
    me.count    # ✅ OK: internal accessible in same module
    me.capacity  # ✅ OK: public
}
```

```razorforge
# File: myapp/list_helpers.rf
namespace myapp  # ❌ DIFFERENT module

import Collections/List

# Extension method in different module
public routine List.my_helper<T>() {
    me.buffer   # ❌ CE: private
    me.count    # ❌ CE: internal not accessible
    me.capacity  # ✅ OK: public
}
```

**Key Rules for Extension Methods:**

1. **`private`** - Never accessible (file-only)
2. **`family`** - Only accessible if the extension method file declares an inheritor (entity only)
3. **`internal`** - Accessible in same module
4. **`public`** - Always accessible

```razorforge
# File: myapp/dog_extensions.rf
import stdlib/Animal

# This file declares an inheritor, so can access family
public entity Dog from Animal {
    # ...
}

# Extension method in file that declares inheritor
public routine Animal.extended_operation() {
    me.family_field  # ✅ OK: This file declares Dog, an inheritor of Animal
}
```

```razorforge
# File: myapp/animal_helpers.rf
import stdlib/Animal

# Extension method in file that does NOT declare an inheritor
public routine Animal.helper() {
    me.family_field  # ❌ CE: This file doesn't declare an inheritor
    me.public_field   # ✅ OK: public
}
```

---

## Default Access Levels

If no access modifier is specified:

| Context                                     | Default Access        |
|---------------------------------------------|-----------------------|
| Type declaration (entity, resident, record) | `private` (file-only) |
| Field inside type                           | `private` (file-only) |
| Method (routine TypeName.method_name)       | `public`              |
| Top-level routine                           | `private` (file-only) |

**Key principle:** Methods are **public by default** to encourage clear APIs. Fields are **private by default** to
encourage encapsulation.

---

## Getter/Setter Access Control

RazorForge and Suflae support fine-grained access control for field getters and setters, similar to Swift's
`private(set)` syntax.

### Syntax

```razorforge
<getter-access> <setter-access>(set) var field: Type
```

The setter access MUST be equal to or more restrictive than the getter access.

### Access Hierarchy for Validation

```
private < family < internal < public
```

### The 10 Valid Combinations

| #  | Syntax                  | Getter Access | Setter Access | Use Case                            |
|----|-------------------------|---------------|---------------|-------------------------------------|
| 1  | `public`                | public        | public        | Fully mutable public field          |
| 2  | `public internal(set)`  | public        | internal      | Public read, module write           |
| 3  | `public family(set)`    | public        | family        | Public read, inheritor write        |
| 4  | `public private(set)`   | public        | private       | Public read, private write (common) |
| 5  | `internal`              | internal      | internal      | Module-internal mutable field       |
| 6  | `internal family(set)`  | internal      | family        | Module read, inheritor write        |
| 7  | `internal private(set)` | internal      | private       | Module read, private write          |
| 8  | `family`                | family        | family        | Inheritor-only mutable field        |
| 9  | `family private(set)`   | family        | private       | Inheritor read, private write       |
| 10 | `private`               | private       | private       | Fully private field                 |

### Examples

```razorforge
public entity List<T> {
    # Public read, private write (most common pattern)
    public private(set) var count: uaddr

    # Module read, private write
    internal private(set) var version: u32

    # Public read, module write (allows same-module optimization)
    public internal(set) var capacity: uaddr

    # Fully public (mutable)
    public var name: Text

    # Fully private
    private var buffer: pointer
}
```

```razorforge
public entity Shape {
    # Family read, private write (inheritors can read, only this file can write)
    family private(set) var bounds: Rect

    # Public read, family write (anyone can read, inheritors can write)
    public family(set) var transform: Mat4
}
```

### Validation Rules

**Valid combinations** follow the hierarchy `private < family < internal < public`:

```razorforge
# ✅ Valid: Setter is more restrictive than getter
public private(set) var x: s32      # public read, private write
public family(set) var y: s32       # public read, family write
public internal(set) var z: s32        # public read, internal write
internal private(set) var a: s32       # internal read, private write
internal family(set) var b: s32        # internal read, family write
family private(set) var c: s32      # family read, private write
```

**Invalid combinations** violate the hierarchy:

```razorforge
# ❌ CE: Setter cannot be less restrictive than getter
private public(set) var x: s32      # ❌ Compile Error
private internal(set) var y: s32       # ❌ Compile Error
private family(set) var z: s32      # ❌ Compile Error
family internal(set) var a: s32        # ❌ Compile Error
family public(set) var b: s32       # ❌ Compile Error
local public(set) var c: s32        # ❌ Compile Error
```

### Common Patterns

#### Pattern 1: Public Counter (Read-Only from Outside)

```razorforge
public entity Database {
    # Users can read count, but only internal code can modify
    public private(set) var connection_count: u32
}

routine Database.connect() {
    me.connection_count = me.connection_count + 1  # ✅ OK: same file
}

# Usage
let db = Database()
show(db.connection_count)  # ✅ OK: public read
db.connection_count = 5    # ❌ CE: setter is private
```

#### Pattern 2: Module-Internal State with Public Read

```razorforge
# File: stdlib/Collections/List.rf
namespace Collections

public entity List<T> {
    # External code can read, same module can write
    public internal(set) var capacity: uaddr
    internal private(set) var version: u32  # Module read, private write
}

# File: stdlib/Collections/List.Algorithms.rf
namespace Collections

routine List.optimize<T>() {
    me.capacity = me.capacity * 2  # ✅ OK: same module
    me.version = me.version + 1  # ❌ CE: setter is private (different file)
}
```

#### Pattern 3: Inheritance-Friendly Fields

```razorforge
public entity Shape {
    # Inheritors can read and write, external code can only read
    public family(set) var layer: u32

    # Inheritors can read, only base type can write
    family private(set) var internal_id: u64
}

public entity Circle from Shape {
    # inherits from Shape
}

routine Circle.move_to_layer(new_layer: u32) {
    me.layer = new_layer  # ✅ OK: declares inheritor, family setter
}

routine Circle.get_id() -> u64 {
    return me.internal_id  # ✅ OK: family getter
}

routine Circle.set_id(id: u64) {
    me.internal_id = id  # ❌ CE: setter is private
}
```

### Special Rules for `family`

Since `family` is only available for `entity` types:

```razorforge
# ✅ OK: entity can use family
public entity Animal {
    family var species: Text
    public family(set) var age: u32
}

# ❌ CE: record cannot use family
public record Point {
    family x: s32  # ❌ Compile Error: 'family' only valid for entity
    y: s32  # ❌ Compile Error: 'family' only valid for entity
}
```

### Comparison with Other Languages

| Language              | Getter/Setter Syntax                 | Notes                                  |
|-----------------------|--------------------------------------|----------------------------------------|
| **RazorForge/Suflae** | `public private(set) var x: s32`     | 10 valid combinations, hierarchy-based |
| **Swift**             | `public private(set) var x: Int`     | Similar approach, inspiration          |
| **C#**                | `public int X { get; private set; }` | Property syntax, verbose               |
| **Kotlin**            | `var x: Int private set`             | Similar but reversed order             |
| **Rust**              | Separate getter/setter methods       | No built-in syntax                     |

**Key Difference:** RazorForge/Suflae's `family` access level (inheritor-declaration-scoped) provides more granular
control than traditional "protected" modifiers.

---

## Design Rationale

### Why Four Levels?

1. **`private` (file-only)** — Tightest encapsulation, prevents misuse even within module
2. **`family` (inheritor declarations)** — Protected access for type hierarchies
3. **`internal` (module-wide)** — Multi-file organization with encapsulation
4. **`public` (global)** — Explicit public API

### Why Inheritor-Declaration-Scoped `family`?

**Goal:** Support inheritance while preventing accidental protected access from non-inheriting code.

**Solution:** Scope protected members to inheritor declarations:

- Accessible in the base type's declaring file
- Accessible in any file that declares an inheritor (same or different module)
- NOT accessible in files that just use/receive the type without inheriting
- Prevents accidental protected access from unrelated code

### Why Module = Namespace?

**Consistency:** The namespace declaration defines the module:

- `namespace Collections` in all files → same module
- Enables multi-file organization with clear boundaries
- Aligns with `internal` access control

---

## Common Patterns

### Pattern 1: Private Implementation, Public(Module) State, Public API

```razorforge
# File: stdlib/Collections/Deque.rf
namespace Collections

public entity Deque<T> {
    # Private implementation details
    private var buffer: pointer
    private var mask: uaddr

    # Module-internal state for algorithms
    internal var head: uaddr
    internal var tail: uaddr
    internal var count: uaddr

    # Public API
    public var capacity: uaddr
}

# File: stdlib/Collections/Deque.Algorithms.rf
namespace Collections

public routine Deque.rotate_left<T>(positions: uaddr) {
    # Can access internal state
    me.head = (me.head + positions) & me.mask  # ❌ CE: mask is private

    # Need to use public API or make mask local
}
```

### Pattern 2: Type Hierarchy with Family Access

```razorforge
# File: stdlib/Graphics/Shape.rf
namespace Graphics

public entity Shape {
    family var bounds: Rect    # Accessible to inheritors
    family var transform: Mat4
}

routine Shape.draw() {
    # Public interface (public by default)
}

public entity Rectangle from Shape {
    # inherits from Shape
}

private routine Rectangle.internal_update() {
    me.bounds = calculate_bounds()  # ✅ OK: inheritor in base file
}
```

```razorforge
# File: myapp/CustomShape.rf
import Graphics/Shape

public entity CustomCircle from Shape {
    # inherits from Shape
}

routine CustomCircle.resize(radius: f64) {
    me.bounds = Rect.from_circle(radius)  # ✅ OK: declares inheritor
    me.transform = Mat4.scale(radius)     # ✅ OK: declares inheritor
}
```

### Pattern 3: Multi-File Module Implementation

```razorforge
# File: stdlib/Collections/Dict.rf
namespace Collections

public entity Dict<K, V> {
    private var buckets: pointer
    internal var count: uaddr
    internal var capacity: uaddr
    public var length: uaddr
}

# File: stdlib/Collections/Dict.Resize.rf
namespace Collections

routine Dict.internal_resize<K, V>() {
    # Can access internal members
    let new_capacity = me.capacity * 2uaddr
    # ...
}

# File: stdlib/Collections/Dict.Hash.rf
namespace Collections

routine Dict.internal_rehash<K, V>() {
    # Can access internal members
    for i in 0uaddr..me.capacity {
        # ...
    }
}
```

---

## Comparison with Other Languages

| Concept        | RazorForge/Suflae             | C#                                  | Rust         | Java              | C++         |
|----------------|-------------------------------|-------------------------------------|--------------|-------------------|-------------|
| File-only      | `private`                     | `private` (file in partial classes) | `pub(self)`  | —                 | —           |
| Protected      | `family` (declaration-scoped) | `protected`                         | —            | `protected`       | `protected` |
| Module/Package | `internal`                    | `internal`                          | `pub(crate)` | `package-private` | —           |
| Public         | `public`                      | `public`                            | `pub`        | `public`          | `public`    |

**Key Difference:** RazorForge/Suflae's `family` is **declaration-scoped**, accessible only in files that
declare an inheritor. Java/C#/C++ allow protected access on any instance, even in non-inheriting code.

---

## Suflae Syntax

Suflae uses the same access modifiers with identical semantics:

```suflae
# File: stdlib/Collections/List.sf
namespace Collections

public entity List<T>:
    private var buffer: pointer       # File-only
    internal var count: uaddr            # Module-wide
    public var capacity: uaddr         # Everywhere

# Methods declared outside entity scope
private routine List.internal_helper<T>():
    # File-only method

internal routine List.module_helper<T>():
    # Module-wide method

routine List.push<T>(value: T):
    # Public method (public by default)
```

Same four levels, same semantics, different syntax. Note that:

- Methods are declared outside the entity scope using `routine TypeName.method_name()` syntax
- Methods are **public by default** - no need to specify `public` unless you want to be explicit

---

## Summary

| Access Level              | Keyword    | Scope                      | Use Case                                  |
|---------------------------|------------|----------------------------|-------------------------------------------|
| **File-only**             | `private`  | This file only             | Implementation details, internal state    |
| **Inheritor declaration** | `family`   | Files declaring inheritors | Protected members, type hierarchy         |
| **Module-wide**           | `internal` | Same namespace/module      | Multi-file organization, module internals |
| **Global**                | `public`   | Everywhere                 | Public API, exported functionality        |

**Design Principles:**

1. **Methods public by default** — Encourages clear, discoverable APIs
2. **Fields private by default** — Encourages encapsulation and information hiding
3. **Declaration-scoped protected** — `family` only accessible where inheritors are declared
4. **Module = namespace** — Clear boundaries for multi-file organization
5. **Universal** — Same rules for entity, resident, record (except `family` which is entity-only)

## See Also

- [RazorForge Types](RazorForge-Types.md) - Type system overview
- [RazorForge Routines](RazorForge-Routines.md) - Extension methods and privacy
- [Suflae Types](Suflae-Types.md) - Suflae type declarations
