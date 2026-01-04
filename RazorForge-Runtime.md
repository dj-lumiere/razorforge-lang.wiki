# Runtime System in RazorForge

## Overview

The runtime provides essential services with a clear separation:

- **CompilerService**—Compile-time metadata available at runtime (zero overhead)
- **Reflection**—Runtime state introspection (opt-in with `@reflectable`)

## Philosophy

| Module          | Purpose                                         | Overhead                         |
|-----------------|-------------------------------------------------|----------------------------------|
| CompilerService | Structure metadata (field names, types, sizes)  | Zero (embedded at compile time)  |
| Reflection      | Runtime state (memory, RC, locks, variant case) | Opt-in (`@reflectable` required) |

**Key distinction:**

- CompilerService answers: "What fields does this type have?"
- Reflection answers: "What is the actual value/state right now?"

---

# CompilerService

CompilerService provides compile-time metadata at runtime with **zero overhead**—all data is embedded during
compilation. APIs work as extension methods on instances.

## Usage

```razorforge
import Runtime/CompilerService

routine debug_info(value: Person) {
    show("Type: {value.type_name()}")
    show("Variable: {value.var_name()}")
    show("Fields: {value.field_names()}")
    show("Size: {value.data_size()}")
}
```

## Type Metadata (Extension Methods)

### `obj.type_name() -> Text`

Returns the compile-time type name as declared in source.

```razorforge
let user = Person("Alice", 30)
show(user.type_name())  # "Person"

let numbers = List<S32>()
show(numbers.type_name())  # "List<S32>"
```

### `obj.field_names() -> List<Text>`

Returns field names for records and entities.

```razorforge
entity Person {
    public var name: Text
    public var age: S32
}

let p = Person("Alice", 30)
show(p.field_names())  # ["name", "age"]
```

### `obj.field_count() -> S64`

Returns the number of fields.

### `obj.data_size() -> MemorySize`

Returns the compile-time memory size.

```razorforge
let size = user.data_size()  # Size of Person type
```

### `obj.align_size() -> MemorySize`

Returns the memory alignment requirement.

### `obj.has_method(name: Text) -> Bool`

Checks if type has a method with the given name.

```razorforge
let list = List<S32>()
show(list.has_method("push"))  # true
show(list.has_method("foo"))   # false
```

### `obj.attributes() -> List<Attribute>`

Returns compile-time attributes attached to the type.

```razorforge
@Serializable
@Debug
entity User {
    public var name: Text
}

let u = User("Alice")
show(u.attributes())  # [Attribute("Serializable"), Attribute("Debug")]
```

### `obj.module_name() -> Text`

Returns the module where the type is defined.

### `obj.var_name() -> Text`

Returns the variable name as it appears in source.

```razorforge
let user_data = Person("John", 25)
show(user_data.var_name())  # "user_data"
```

## Source Location (Standalone Functions)

These are standalone functions for call-site context:

### `get_line_number() -> S64`

Returns the current line number in source.

### `get_column_number() -> S64`

Returns the current column position.

### `get_file_name() -> Text`

Returns the current source file name.

### `get_caller_name() -> Text`

Returns the name of the calling function.

### `get_current_module() -> Text`

Returns the current module name.

---

# Reflection

Reflection provides **runtime state introspection**. In RazorForge, types must be marked with `@reflectable`.

## Safety Model

- Types must be marked with `@reflectable` to enable reflection
- Reflection respects access modifiers—no private field access
- All operations return proper types or throw exceptions

## Usage

```razorforge
import Runtime/Reflection

@reflectable
entity User {
    public var name: Text
    public var age: S32
}

routine inspect(user: User) {
    show("Declared: {user.declared_type()}")
    show("Actual: {user.actual_type()}")
    show("Name field: {user.field_value<Text>(\"name\")}")
}
```

Without `@reflectable`, reflection operations throw `ReflectionNotSupportedError`.

---

## Type Identity

For `@erased` dynamic dispatch support:

### `obj.declared_type() -> Text`

Returns the compile-time declared type (what the variable is declared as).

### `obj.actual_type() -> Text`

Returns the runtime actual type (what the value really is).

### `obj.is_erased() -> Bool`

Returns true if declared type differs from actual type (dynamic dispatch active).

```razorforge
protocol Drawable {
    routine draw()
}

@reflectable
entity Circle follows Drawable {
    public var radius: F64
    routine draw() { ... }
}

# Static dispatch (default)
let circle: Circle = Circle(radius: 5.0)
circle.declared_type()  # "Circle"
circle.actual_type()    # "Circle"
circle.is_erased()      # false

# Dynamic dispatch with @erased
@erased
let drawable: Drawable = Circle(radius: 5.0)
drawable.declared_type()  # "Drawable"
drawable.actual_type()    # "Circle"
drawable.is_erased()      # true
```

---

## Object Identity

For entity and resident types (reference types with identity):

### `obj.id() -> ObjectId`

Returns a hashed object identity. This is **not** the memory address—it's a secure hash that allows identity
comparison without exposing memory layout.

```razorforge
let user1 = User("Alice", 30)
let user2 = user1  # Same object
let user3 = User("Alice", 30)  # Different object, same values

show(user1.id() == user2.id())  # true (same object)
show(user1.id() == user3.id())  # false (different objects)
```

**Note:** `id()` is only available for entity and resident types. Records and choices are value types without identity.

---

## Runtime Memory

### `obj.runtime_size() -> MemorySize`

Returns the actual memory footprint at runtime (may differ from compile-time size for variants).

```razorforge
let user = User("Alice", 30)
show("Runtime size: {user.runtime_size()}")
```

---

## Value Access

### `obj.get_field_value!<T>(name: Text) -> T`

Reads the value of a public field by name.

```razorforge
@reflectable
entity Person {
    public var name: Text
    public var age: S32
}

let p = Person("Alice", 30)
let name = p.get_field_value!<Text>("name")  # "Alice"
let age = p.get_field_value!<S32>("age")     # 30

# Type mismatch throws TypeMismatchError
# p.get_field_value!<S32>("name")  # Error!
```

### `obj.set_field_value<T>!(name: Text, value: T)`

Sets the value of a public mutable field by name.

```razorforge
p.set_field_value!("age", 31)
show(p.age)  # 31
```

---

## Variant State

For variant types:

### obj.active_case() -> Text

Returns the name of the currently active variant case.

### obj.get_case_value!<C>() -> C

Returns the value as the specified case type.

```razorforge
record CircleInfo {
    radius: F64
}
    
record RectangleInfo {
    width: F64
    height: F64
}

@reflectable
variant Shape {
    CIRCLE: CircleInfo
    RECTANGLE: RectangleInfo
}

let shape: Shape = CIRCLE(CircleInfo(5.0))
show(shape.active_case())  # "CIRCLE"

let radius = shape.get_case_value!<CIRCLE>().radius  # 5.0
```

---

## Reference Counting State

For shared references:

### obj.ref_count() -> S64

Returns the current reference count.

```razorforge
let shared = user.share()
show(shared.ref_count())  # 1

let copy = shared
show(shared.ref_count())  # 2
```

---

## Lock State

For `Shared<T>` with lock policies:

### obj.is_locked() -> Bool

Returns true if the object is currently locked.

### obj.get_lock_holder!() -> ThreadId

Returns the thread ID holding the lock, or throws AbsentValueError if unlocked.

```razorforge
let shared = counter.share<Mutex>()

seizing shared as c {
    show(shared.is_locked())     # true
    show(shared.get_lock_holder!())   # current_thread_id
}

show(shared.is_locked())  # false
```

---

## TypeInfo Record

For detailed type introspection:

```razorforge
entity TypeInfo {
    var name: Text
    var module: Text
    var kind: TypeKind  # ENTITY, RECORD, RESIDENT, CHOICE, VARIANT, MUTANT, ROUTINE, PROTOCOL
    var fields: List<FieldInfo>
    var protocols: List<ProtocolInfo>
    var attributes: List<Attribute>
    var size: MemorySize
    var alignment: MemorySize
}

entity FieldInfo {
    var name: Text
    var type_name: Text
    var offset: MemorySize
    var is_mutable: Bool
}

entity ProtocolInfo {
    var name: Text
    var methods: List<MethodInfo>
}

entity MethodInfo {
    var name: Text
    var parameters: List<ParameterInfo>
    var return_type: Text
}
```

### obj.type_info() -> TypeInfo

Returns full type information.

```razorforge
let info = user.type_info()
show(info.name)    # "User"
show(info.kind)    # TypeKind.ENTITY
show(info.fields)  # [FieldInfo(...), ...]
```

---

## What's NOT in Runtime

These belong elsewhere:

| Feature                                                          | Where It Belongs                                    |
|------------------------------------------------------------------|-----------------------------------------------------|
| `Json.__create__!(from: Text)` / `Text.__create__(from: Json)`   | `Serialization` module, `JsonConvertible` protocol  |
| `Json.__create__!(from: Bytes)` / `Bytes.__create__(from: Json)` | `Serialization` module, `ByteSerializable` protocol |
| `copy()`                                                         | Built-in for record/resident/entity/choice          |
| `hash()`                                                         | Built-in default for record/choice                  |
| `==` (`__eq__`)                                                  | Built-in operator for record/resident/entity/choice |

---

## See Also

- [RazorForge Attributes](RazorForge-Attributes) - `@reflectable` and other attributes
- [Suflae Runtime](Suflae-Runtime) - Suflae version (reflection always available)
- [RazorForge Memory Model](RazorForge-Memory-Model) - Memory management details
