# Runtime System in Suflae

## Overview

The runtime provides essential services with a clear separation:

- **CompilerService**—Compile-time metadata available at runtime (zero overhead)
- **Reflection**—Runtime state introspection (always available)

## Philosophy

| Module          | Purpose                                          | Overhead                        |
|-----------------|--------------------------------------------------|---------------------------------|
| CompilerService | Structure metadata (field names, types, sizes)   | Zero (embedded at compile time) |
| Reflection      | Runtime state (memory, GC, actors, variant case) | Built-in (always available)     |

**Key distinction:**

- CompilerService answers: "What fields does this type have?"
- Reflection answers: "What is the actual value/state right now?"

**Suflae difference:** Reflection is always available—no opt-in required. This matches Suflae's "just write code"
philosophy.

---

# CompilerService

CompilerService provides compile-time metadata at runtime with **zero overhead**—all data is embedded during
compilation. APIs work as extension methods on instances.

## Usage

```suflae
import Runtime/CompilerService

routine debug_info(value: Person):
    show(f"Type: {value.type_name()}")
    show(f"Variable: {value.var_name()}")
    show(f"Fields: {value.field_names()}")
    show(f"Size: {value.data_size()}")
```

## Type Metadata (Extension Methods)

### obj.type_name() -> Text

Returns the compile-time type name as declared in source.

```suflae
let user = Person("Alice", 30)
show(user.type_name())  # "Person"

let numbers = List<Integer>()
show(numbers.type_name())  # "List<Integer>"
```

### obj.field_names() -> List<Text>

Returns field names for records and entities.

```suflae
entity Person:
    public var name: Text
    public var age: Integer

let p = Person("Alice", 30)
show(p.field_names())  # ["name", "age"]
```

### obj.field_count() -> Integer

Returns the number of fields.

### obj.data_size() -> MemorySize

Returns the compile-time memory size.

```suflae
let size = user.data_size()  # Size of Person type
```

### obj.align_size() -> MemorySize

Returns the memory alignment requirement.

### obj.has_method(name: Text) -> Bool

Checks if type has a method with the given name.

```suflae
let list = List<Integer>()
show(list.has_method("push"))  # true
show(list.has_method("foo"))   # false
```

### obj.attributes() -> List<Attribute>

Returns compile-time attributes attached to the type.

```suflae
@Serializable
@Debug
entity User:
    public var name: Text

let u = User("Alice")
show(u.attributes())  # [Attribute("Serializable"), Attribute("Debug")]
```

### obj.module_name() -> Text

Returns the module where the type is defined.

### obj.var_name() -> Text

Returns the variable name as it appears in source.

```suflae
let user_data = Person("John", 25)
show(user_data.var_name())  # "user_data"
```

## Source Location (Standalone Functions)

These are standalone functions for call-site context:

### get_line_number() -> Integer

Returns the current line number in source.

### get_column_number() -> Integer

Returns the current column position.

### get_file_name() -> Text

Returns the current source file name.

### get_caller_name() -> Text

Returns the name of the calling function.

### get_current_module() -> Text

Returns the current module name.

---

# Reflection

Reflection provides **runtime state introspection**. In Suflae, reflection is **always available**—no annotations
required.

## Safety Model

- All types have reflection support built-in
- Reflection respects access modifiers—no private field access
- All operations return proper types or throw exceptions

## Usage

```suflae
import Runtime/Reflection

entity User:
    public var name: Text
    public var age: Integer

routine inspect(user: User):
    show(f"Declared: {user.declared_type()}")
    show(f"Actual: {user.actual_type()}")
    show(f"Name field: {user.field_value<Text>('name')}")
```

---

## Type Identity

In Suflae, type erasure is **automatic**—no `@erased` annotation required. The compiler infers erasure when:

- Varargs contain mixed types (e.g., `show("text", 123, true)`)
- Calling RazorForge libraries that use `@erased`
- Protocol-typed variables

### obj.declared_type() -> Text

Returns the compile-time declared type (what the variable is declared as).

### obj.actual_type() -> Text

Returns the runtime actual type (what the value really is).

### obj.is_erased() -> Bool

Returns true if the value is currently accessed through an erased interface.

```suflae
protocol Drawable:
    routine draw()

entity Circle follows Drawable:
    public var radius: Decimal
    routine draw():
        ...

# Concrete type - not erased
let circle = Circle(radius: 5.0)
circle.declared_type()  # "Circle"
circle.actual_type()    # "Circle"
circle.is_erased()      # false

# Protocol type - automatically erased
let drawable: Drawable = Circle(radius: 5.0)
drawable.declared_type()  # "Drawable"
drawable.actual_type()    # "Circle"
drawable.is_erased()      # true

# Varargs - automatically erased
show("text", 123, true, sep=" ")
# Each argument is erased to support mixed types
```

---

## Object Identity

For entity types (reference types with identity):

### obj.id() -> ObjectId

Returns a hashed object identity. This is **not** the memory address—it's a secure hash that allows identity
comparison without exposing memory layout.

```suflae
let user1 = User("Alice", 30)
let user2 = user1  # Same object
let user3 = User("Alice", 30)  # Different object, same values

show(user1.id() == user2.id())  # true (same object)
show(user1.id() == user3.id())  # false (different objects)
```

**Note:** `id()` is only available for entity types. Records and choices are value types without identity.

---

## Runtime Memory

### obj.runtime_size() -> MemorySize

Returns the actual memory footprint at runtime (may differ from compile-time size for variants).

```suflae
let user = User("Alice", 30)
show(f"Runtime size: {user.runtime_size()}")
```

---

## Value Access

### obj.field_value<T>(name: Text) -> T

Reads the value of a public field by name.

```suflae
entity Person:
    public var name: Text
    public var age: Integer

let p = Person("Alice", 30)
let name = p.field_value<Text>("name")       # "Alice"
let age = p.field_value<Integer>("age")      # 30

# Type mismatch throws TypeMismatchError
# p.field_value<Integer>("name")  # Error!
```

### obj.set_field!(name: Text, value: T)

Sets the value of a public mutable field by name.

```suflae
p.set_field!("age", 31)
show(p.age)  # 31
```

---

## Variant State

For variant types:

### obj.active_case() -> Text

Returns the name of the currently active variant case.

### obj.get_case_value!<C>() -> C

Returns the value as the specified case type.

```suflae
record CircleInfo:
    radius: F64

record RectangleInfo:
    width: F64
    height: F64

variant Shape:
    CIRCLE: CircleInfo
    RECTANGLE: RectangleInfo

let shape: Shape = CIRCLE(CircleInfo(5.0))
show(shape.active_case())  # "Shape.CIRCLE"

let radius = shape.get_case_value!<CIRCLE>().radius  # 5.0
```

---

## GC State

For garbage collection information:

```suflae
choice GCGeneration:
    YOUNG
    OLD
    PERMANENT
```

### obj.gc_generation() -> GCGeneration

Returns which GC generation the object is in.

```suflae
let user = User("Alice", 30)
show(user.gc_generation())  # GCGeneration.YOUNG

# After surviving several GC cycles...
show(user.gc_generation())  # GCGeneration.OLD
```

---

## Actor State

For shared actors (`.share()` creates an actor in Suflae):

### obj.is_shared() -> Bool

Returns true if the object is a shared actor.

### obj.queue_length() -> Integer

Returns the number of pending messages in the actor's queue.

```suflae
let counter = Counter(value: 0).share()

counter.increment()  # Fire-and-forget message
counter.increment()

show(counter.is_shared())     # true
show(counter.queue_length())  # May show pending messages
```

---

## TypeInfo Entity

For detailed type introspection:

```suflae
choice TypeKind:
    ENTITY
    RECORD
    CHOICE
    VARIANT
    ROUTINE
    PROTOCOL

entity TypeInfo:
    public var name: Text
    public var module: Text
    public var kind: TypeKind
    public var fields: List<FieldInfo>
    public var protocols: List<ProtocolInfo>
    public var attributes: List<Attribute>
    public var size: MemorySize
    public var alignment: MemorySize

entity FieldInfo:
    public var name: Text
    public var type_name: Text
    public var offset: MemorySize
    public var is_mutable: Bool

entity ProtocolInfo:
    public var name: Text
    public var methods: List<MethodInfo>

entity MethodInfo:
    public var name: Text
    public var parameters: List<ParameterInfo>
    public var return_type: Text
```

### obj.type_info() -> TypeInfo

Returns full type information.

```suflae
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
| `copy()`                                                         | Built-in for record/entity/choice                   |
| `hash()`                                                         | Built-in default for record/choice                  |
| `==` (`__eq__`)                                                  | Built-in operator for record/entity/choice          |

---

## See Also

- [Suflae Attributes](Suflae-Attributes) - Attributes in Suflae
- [RazorForge Runtime](RazorForge-Runtime) - RazorForge version (reflection opt-in)
- [Suflae Memory Model](Suflae-Memory-Model) - GC details
- [Suflae Concurrency Model](Suflae-Concurrency-Model) - Actor model details
