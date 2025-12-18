# Runtime System

## Overview

The runtime provides essential services for both languages with a clear safety hierarchy:

- **CompilerService**—Compile-time information available at runtime (always safe)
- **Reflection**—Runtime type introspection (opt-in in RazorForge, always available in Suflae)

## Safety Philosophy

The runtime follows RazorForge's "explicit over implicit" design:

- **Safe by default**: CompilerService provides rich compile-time info without runtime overhead
- **Opt-in complexity**: Reflection requires explicit import and enables codegen

**Note**: Dangerous operations like ObjectHacker and Mutant have been moved to
the [Reality Bender](https://github.com/dj-lumiere/razorforge-lang/wiki/Reality-Bender) module

# CompilerService

CompilerService provides compile-time information at runtime with **zero overhead**—all data is embedded during
compilation.

## Usage

```razorforge
import Runtime/CompilerService

routine debug_type<T>(value: T) {
    let type_name = type_name<T>()
    let size = byte_size<T>()
    show("Type: {type_name}, Size: {size}")
}
```

## Type Information

### type_name<T>() -> Text<letter32>

Returns the compile-time type name as it appears in source code.

```razorforge
let name = type_name<List<s32>>()
# Returns: "List<s32>"
```

### field_names<T>() -> List<Text<letter32>>

Returns a list of field names for records and entities.

```razorforge
record Person { name: Text, age: s32 }
let fields = field_names<Person>()
# Returns: ["name", "age"]
```

### field_count<T>() -> s64

Returns the number of fields in the type.

```razorforge
let count = field_count<Person>()
# Returns: 2
```

### byte_size<T>() -> MemorySize

Returns the memory size of the type in bytes.

```razorforge
let size = byte_size<s32>()
# Returns: 4B
```

### align_size<T>() -> MemorySize

Returns the memory alignment requirement of the type.

```razorforge
let align = align_size<s32>()
# Returns: 4B
```

## Method Inspection

### has_method<T>(name: Text<letter32>) -> bool

Checks if a type has a method with the given name at compile time.

```razorforge
let has_push = has_method<List<s32>>("push")
# Returns: true
```

## Source Location

These functions provide source code location information for debugging and error reporting.

### get_line_number() -> s64

Returns the current line number in source code.

### get_column_number() -> s64

Returns the current column position in source code.

### get_file_name() -> Text<letter32>

Returns the current source file name.

### get_caller_name() -> Text<letter32>

Returns the name of the calling function.

### var_name<T>(value: T) -> Text<letter32>

Returns the variable name as it appears in source code.

```razorforge
let user_data = Person("John", 25)
let var_name = var_name(user_data)
# Returns: "user_data"
```

## Module and Attributes

### get_current_module() -> Text<letter32>

Returns the current module name.

### get_attributes<T>() -> List<Attribute>

Returns compile-time attributes attached to a type.

```razorforge
@Serializable
@Debug
record User { name: Text }

let attrs = get_attributes<User>()
# Returns: [Attribute("Serializable"), Attribute("Debug")]
```

# Reflection

Reflection provides **runtime type introspection** and **dynamic code generation**. It's optional in RazorForge (
requires explicit import) but always available in Suflae.

## Safety Model

- **RazorForge**: Opt-in at two levels:
  1. Types must be marked with `@reflectable` to enable reflection metadata
  2. Reflection module must be imported to use reflection operations
- **Suflae**: Always available—everything inherits from SuflaeObject
- **Public only**: Reflection respects access modifiers—no private field/method access
- **Type safe**: All operations return proper types or throw exceptions

## Usage in RazorForge

Types must be marked with `@reflectable` to enable reflection support:

```razorforge
import Runtime/Reflection

@reflectable
entity User {
    name: Text
    age: s32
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

Without `@reflectable`, reflection operations will throw `ReflectionNotSupportedError`:

```razorforge
entity Person {  # Missing @reflectable
    name: Text
}

let p = Person("Alice")
# reflection.get_type_name(p)  # Error: ReflectionNotSupportedError
```

## Usage in Suflae

```suflae
import Runtime/Reflection

routine inspect_anything(obj: SuflaeObject) {
    let type_name = reflection.get_type_name(obj)
    let methods = reflection.get_public_methods(obj)

    show("Object type: {type_name}")
    show("Available methods:")
    for method in methods {
        show("  {method.name}({method.parameters})")
    }
}
```

## Type Information

### get_type_name(obj) -> Text

Returns the runtime type name of an object.

```razorforge
entity Person { name: Text, age: s32 }
let p = Person("Alice", 30)
let name = reflection.get_type_name(p)
# Returns: "Person"
```

### get_type_id(obj) -> TypeId

Returns a unique identifier for the object's type, useful for type comparisons.

```razorforge
let id1 = reflection.get_type_id(person1)
let id2 = reflection.get_type_id(person2)
if id1 == id2 {
    show("Same type")
}
```

### get_base_types(obj) -> List<Type>

Returns the inheritance chain for the object (entities only).

```razorforge
entity Employee from Person { salary: s32 }
let emp = Employee("Bob", 25, 50000)
let bases = reflection.get_base_types(emp)
# Returns: [Type("Person"), Type("Entity")]
```

### get_interfaces(obj) -> List<Protocol>

Returns all protocols implemented by the object's type.

```razorforge
protocol Drawable { routine draw() }
entity Circle follows Drawable { radius: f32 }

let circle = Circle(5.0)
let protocols = reflection.get_interfaces(circle)
# Returns: [Protocol("Drawable")]
```

## Field Access

### get_field_value(obj, field_name) -> Any

Reads the value of a public field by name.

```razorforge
let value = reflection.get_field_value(person, "name")
# Returns: Any containing "Alice"
```

### set_field_value!(obj, field_name, value)

Sets the value of a public field by name. The `!` indicates it can throw if the field doesn't exist or is the wrong
type.

```razorforge
reflection.set_field_value!(person, "age", 31)
# person.age is now 31
```

## Method Access

### get_public_methods(obj) -> List<MethodInfo>

Returns information about all public methods available on the object.

```razorforge
let methods = reflection.get_public_methods(person)
for method in methods {
    show("Method: {method.name}")
    show("Returns: {method.return_type}")
    show("Parameters: {method.parameters}")
}
```

## Object Creation/Manipulation

### get_object_size(obj) -> Size

Returns the actual runtime size of an object in memory.

```razorforge
let size = reflection.get_object_size(person)
# Returns: 24B - actual memory footprint
```

## Serialization Support

Reflection provides built-in serialization capabilities for objects marked with appropriate attributes.

### get_serializable_fields(obj) -> List<Field>

Returns only fields marked as serializable (via `[Serializable]` attribute or public fields by default).

```razorforge
@Serializable
entity User {
    name: Text
    email: Text
    private password_hash: Text  # Not serializable
}

let user = User("alice", "alice@example.com", "secret")
let fields = reflection.get_serializable_fields(user)
# Returns: [Field("name"), Field("email")]
```

### to_json(obj) -> Text

Serializes an object to JSON format using its serializable fields.

```razorforge
let json = reflection.to_json(user)
# Returns: {"name": "alice", "email": "alice@example.com"}
```

### from_json!(Type, json: Text) -> obj

Deserializes an object from JSON. The `!` indicates it can throw on invalid JSON or type mismatches.

```razorforge
let json = """{"name": "bob", "email": "bob@example.com"}"""
let user = reflection.from_json!(User, json)
# Returns: User instance with name="bob", email="bob@example.com"
```

## See Also

For dangerous runtime operations including ObjectHacker, Variant, and Mutant support, see
the [Reality Bender](https://github.com/dj-lumiere/razorforge-lang/wiki/Reality-Bender) module.
