# Runtime System in RazorForge

## Overview

The runtime provides essential services with a clear safety hierarchy:

- **CompilerService**—Compile-time information available at runtime (always safe)
- **Reflection**—Runtime type introspection (opt-in with `@reflectable`)

## Safety Philosophy

The runtime follows RazorForge's "explicit over implicit" design:

- **Safe by default**: CompilerService provides rich compile-time info without runtime overhead
- **Opt-in complexity**: Reflection requires explicit import and `@reflectable` attribute

---

# CompilerService

CompilerService provides compile-time information at runtime with **zero overhead**—all data is embedded during
compilation.

## Usage

```razorforge
import Runtime/CompilerService

routine debug_type<T>(value: T) {
    let type_name = type_name<T>()
    let size = data_size<T>()
    show("Type: {type_name}, Size: {size}")
}
```

## Type Information

### type_name<T>() -> Text

Returns the compile-time type name as it appears in source code.

```razorforge
let name = type_name<List<S32>>()
# Returns: "List<S32>"
```

### field_names<T>() -> List<Text>

Returns a list of field names for records and entities.

```razorforge
entity Person {
    name: Text
    age: S32
}

let fields = field_names<Person>()
# Returns: ["name", "age"]
```

### field_count<T>() -> S64

Returns the number of fields in the type.

### data_size<T>() -> MemorySize

Returns the memory size of the type in bytes.

```razorforge
let size = data_size<S32>()
# Returns: 4B
```

### align_size<T>() -> MemorySize

Returns the memory alignment requirement of the type.

## Method Inspection

### has_method<T>(name: Text) -> Bool

Checks if a type has a method with the given name at compile time.

```razorforge
let has_push = has_method<List<S32>>("push")
# Returns: true
```

## Source Location

### get_line_number() -> S64

Returns the current line number in source code.

### get_column_number() -> S64

Returns the current column position in source code.

### get_file_name() -> Text

Returns the current source file name.

### get_caller_name() -> Text

Returns the name of the calling function.

### var_name<T>(value: T) -> Text

Returns the variable name as it appears in source code.

```razorforge
let user_data = Person("John", 25)
let var_name = var_name(user_data)
# Returns: "user_data"
```

## Module and Attributes

### get_current_module() -> Text

Returns the current module name.

### get_attributes<T>() -> List<Attribute>

Returns compile-time attributes attached to a type.

```razorforge
@Serializable
@Debug
entity User {
    name: Text
}

let attrs = get_attributes<User>()
# Returns: [Attribute("Serializable"), Attribute("Debug")]
```

---

# Reflection

Reflection provides **runtime type introspection** and is opt-in in RazorForge.

## Safety Model

- Types must be marked with `@reflectable` to enable reflection metadata
- Reflection module must be imported to use reflection operations
- Reflection respects access modifiers—no private field/method access
- All operations return proper types or throw exceptions

## Usage

Types must be marked with `@reflectable`:

```razorforge
import Runtime/Reflection

@reflectable
entity User {
    name: Text
    age: S32
    email: Text
}

routine inspect_object(obj: User) {
    let type_name = reflection.get_type_name(obj)
    let fields = reflection.get_serializable_fields(obj)

    show("Inspecting {type_name}:")
    for field in fields {
        let value = reflection.get_field_value(obj, field.name)
        show("  {field.name}: {value}")
    }
}
```

Without `@reflectable`, reflection operations throw `ReflectionNotSupportedError`:

```razorforge
entity Person {  # Missing @reflectable
    name: Text
}

let p = Person("Alice")
# reflection.get_type_name(p)  # Error: ReflectionNotSupportedError
```

## TypeInfo

`TypeInfo` is the unified type for runtime type introspection. It provides metadata about types.

```razorforge
entity TypeInfo {
    name: Text                      # Type name as declared
    module: Text                    # Module where type is defined
    kind: TypeKind                  # entity, record, resident, choice, etc.
    fields: List<FieldInfo>         # Public fields only
    protocols: List<ProtocolInfo>   # Implemented protocols
    attributes: List<Attribute>     # Type attributes (@reflectable, etc.)
    size: MemorySize                # Memory size
    alignment: MemorySize           # Memory alignment
}

entity FieldInfo {
    name: Text
    type_info: TypeInfo
    offset: MemorySize
    is_mutable: Bool
}

entity ProtocolInfo {
    name: Text
    methods: List<MethodInfo>
}

entity MethodInfo {
    name: Text
    parameters: List<ParameterInfo>
    return_type: TypeInfo
}
```

### get_type_info(obj) -> TypeInfo

Returns the `TypeInfo` for an object's type.

```razorforge
@reflectable
entity Person { name: Text, age: S32 }

let p = Person("Alice", 30)
let info = reflection.get_type_info(p)

show(info.name)                    # "Person"
show(info.kind)                    # TypeKind.entity
show(info.fields.length())         # 2
```

### get_type_name(obj) -> Text

Returns the runtime type name of an object (shortcut for `get_type_info(obj).name`).

### get_type_id(obj) -> TypeId

Returns a unique identifier for the object's type.

### get_protocols(obj) -> List<ProtocolInfo>

Returns all protocols implemented by the object's type.

## Field Access

### get_field_value(obj, field_name) -> Any

Reads the value of a public field by name.

### set_field_value!(obj, field_name, value)

Sets the value of a public field by name.

## Method Access

### get_public_methods(obj) -> List<MethodInfo>

Returns information about all public methods.

## Serialization Support

### get_serializable_fields(obj) -> List<Field>

Returns only fields marked as serializable.

### to_json(obj) -> Text

Serializes an object to JSON format.

### from_json!(Type, json: Text) -> obj

Deserializes an object from JSON.

```razorforge
@Serializable
entity User {
    name: Text
    email: Text
    private password_hash: Text  # Not serializable
}

let json = reflection.to_json(user)
# Returns: {"name": "alice", "email": "alice@example.com"}
```

## See Also

- [RazorForge Attributes](RazorForge-Attributes.md) - `@reflectable` attribute
- [Suflae Runtime](Suflae-Runtime.md) - Suflae version
