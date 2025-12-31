# Runtime System in Suflae

## Overview

The runtime provides essential services:

- **CompilerService**—Compile-time information available at runtime (always safe)
- **Reflection**—Runtime type introspection (always available in Suflae)

## Safety Philosophy

Suflae provides rich runtime capabilities by default:

- **CompilerService**: Rich compile-time info without runtime overhead
- **Reflection**: Always available—all types have reflection support built-in

---

# Compiler Service

Compiler Service provides compile-time information at runtime with **zero overhead**—all data is embedded during
compilation.

## Usage

```suflae
import Runtime/CompilerService

routine debug_type<T>(value: T):
    let type_name = type_name<T>()
    let size = data_size<T>()
    show(f"Type: {type_name}, Size: {size}")
```

## Type Information

### type_name<T>() -> Text

Returns the compile-time type name as it appears in source code.

```suflae
let name = type_name<List<Integer>>()
# Returns: "List<Integer>"
```

### field_names<T>() -> List<Text>

Returns a list of field names for records and entities.

```suflae
entity Person:
    name: Text
    age: Integer

let fields = field_names<Person>()
# Returns: ["name", "age"]
```

### field_count<T>() -> Integer

Returns the number of fields in the type.

### data_size<T>() -> MemorySize

Returns the memory size of the type.

## Method Inspection

### has_method<T>(name: Text) -> Bool

Checks if a type has a method with the given name at compile time.

```suflae
let has_push = has_method<List<Integer>>("push")
# Returns: true
```

## Source Location

### get_line_number() -> Integer

Returns the current line number in source code.

### get_column_number() -> Integer

Returns the current column position in source code.

### get_file_name() -> Text

Returns the current source file name.

### get_caller_name() -> Text

Returns the name of the calling function.

### var_name<T>(value: T) -> Text

Returns the variable name as it appears in source code.

```suflae
let user_data = Person("John", 25)
let var_name = var_name(user_data)
# Returns: "user_data"
```

## Module and Attributes

### get_current_module() -> Text

Returns the current module name.

### get_attributes<T>() -> List<Attribute>

Returns compile-time attributes attached to a type.

```suflae
@Serializable
@Debug
record User:
    name: Text

let attrs = get_attributes<User>()
# Returns: [Attribute("Serializable"), Attribute("Debug")]
```

---

# Reflection

Reflection provides **runtime type introspection** and is always available in Suflae.

## Safety Model

- All types have reflection support built-in
- Reflection respects access modifiers—no private field/method access
- All operations return proper types or throw exceptions

## Usage

```suflae
import Runtime/Reflection

routine inspect_anything(obj: SuflaeObject):
    let type_name = reflection.get_type_name(obj)
    let methods = reflection.get_public_methods(obj)

    show(f"Object type: {type_name}")
    show("Available methods:")
    for method in methods:
        show(f"  {method.name}({method.parameters})")
```

## TypeInfo

`TypeInfo` is the unified type for runtime type introspection. It provides metadata about types.

```suflae
entity TypeInfo:
    name: Text                      # Type name as declared
    module: Text                    # Module where type is defined
    kind: TypeKind                  # entity, record, resident, choice, etc.
    fields: List<FieldInfo>         # Public fields only
    protocols: List<ProtocolInfo>   # Implemented protocols
    attributes: List<Attribute>     # Type attributes
    size: MemorySize                # Memory size
    alignment: MemorySize           # Memory alignment

entity FieldInfo:
    name: Text
    type_info: TypeInfo
    offset: MemorySize
    is_mutable: Bool

entity ProtocolInfo:
    name: Text
    methods: List<MethodInfo>

entity MethodInfo:
    name: Text
    parameters: List<ParameterInfo>
    return_type: TypeInfo
```

### get_type_info(obj) -> TypeInfo

Returns the `TypeInfo` for an object's type.

```suflae
entity Person:
    name: Text
    age: Integer

let p = Person("Alice", 30)
let info = reflection.get_type_info(p)

show(info.name)                    # "Person"
show(info.kind)                    # TypeKind.entity
show(info.fields.length())         # 2
```

### get_type_name(obj) -> Text

Returns the runtime type name of an object (shortcut for `get_type_info(obj).name`).

```suflae
entity Person:
    name: Text
    age: Integer

let p = Person("Alice", 30)
let name = reflection.get_type_name(p)
# Returns: "Person"
```

### get_type_id(obj) -> TypeId

Returns a unique identifier for the object's type.

### get_protocols(obj) -> List<ProtocolInfo>

Returns all protocols implemented by the object's type.

```suflae
protocol Drawable:
    routine draw()

entity Circle follows Drawable:
    radius: Decimal

let circle = Circle(5.0)
let protocols = reflection.get_protocols(circle)
# Returns: [Protocol("Drawable")]
```

## Field Access

### get_field_value(obj, field_name) -> Any

Reads the value of a public field by name.

```suflae
let value = reflection.get_field_value(person, "name")
# Returns: Any containing "Alice"
```

### set_field_value!(obj, field_name, value)

Sets the value of a public field by name.

```suflae
reflection.set_field_value!(person, "age", 31)
# person.age is now 31
```

## Method Access

### get_public_methods(obj) -> List<MethodInfo>

Returns information about all public methods.

```suflae
let methods = reflection.get_public_methods(person)
for method in methods:
    show(f"Method: {method.name}")
    show(f"Returns: {method.return_type}")
```

## Object Information

### get_object_size(obj) -> Size

Returns the actual runtime size of an object in memory.

## Serialization Support

### get_serializable_fields(obj) -> List<Field>

Returns only fields marked as serializable.

### to_json(obj) -> Text

Serializes an object to JSON format.

### from_json!(Type, json: Text) -> obj

Deserializes an object from JSON.

```suflae
@Serializable
entity User:
    name: Text
    email: Text
    private password_hash: Text  # Not serializable

let user = User("alice", "alice@example.com", "secret")
let json = reflection.to_json(user)
# Returns: {"name": "alice", "email": "alice@example.com"}
```

## See Also

- [Suflae Attributes](Suflae-Attributes.md) - Attributes in Suflae
- [RazorForge Runtime](RazorForge-Runtime.md) - RazorForge version
