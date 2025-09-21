# Runtime System

## Overview

The runtime provides essential services for both languages with a clear safety hierarchy:

- **CompilerService** - Compile-time information available at runtime (always safe)
- **Reflection** - Runtime type introspection (opt-in in RazorForge, always available in Cake)

## Safety Philosophy

The runtime follows RazorForge's "explicit over implicit" design:

- **Safe by default**: CompilerService provides rich compile-time info without runtime overhead
- **Opt-in complexity**: Reflection requires explicit import and enables codegen

**Note**: Dangerous operations like ObjectHacker, Variant, and Mutant have been moved to the [Reality Bender](https://github.com/dj-lumiere/razorforge-lang/wiki/Reality-Bender) module

# CompilerService

CompilerService provides compile-time information at runtime with **zero overhead** - all data is embedded during compilation.

## Usage

```razorforge
import runtime/compilerservice

recipe debug_type<T>(value: T) {
    let type_name = compilerservice.get_compile_type_name<T>()
    let size = compilerservice.size_of<T>()
    display("Type: {type_name}, Size: {size}")
}
```

## Type Information

### get_compile_type_name<T>() -> Text
Returns the compile-time type name as it appears in source code.

```razorforge
let name = compilerservice.get_compile_type_name<List<s32>>()
# Returns: "List<s32>"
```

### field_names<T>() -> List<Text>
Returns list of field names for records and entities.

```razorforge
record Person { name: Text, age: s32 }
let fields = compilerservice.field_names<Person>()
# Returns: ["name", "age"]
```

### field_types<T>() -> List<Type>
Returns compile-time type information for each field.

```razorforge
let types = compilerservice.field_types<Person>()
# Returns: [Type("Text"), Type("s32")]
```

### field_count<T>() -> s32
Returns number of fields in the type.

```razorforge
let count = compilerservice.field_count<Person>()
# Returns: 2
```

### size_of<T>() -> Size
Returns the memory size of the type in bytes.

```razorforge
let size = compilerservice.size_of<s64>()
# Returns: Size(8)
```

### align_of<T>() -> Size
Returns the memory alignment requirement of the type.

```razorforge
let align = compilerservice.align_of<s64>()
# Returns: Size(8)
```

## Method Inspection

### has_method<T>(name: Text) -> bool
Checks if a type has a method with the given name at compile time.

```razorforge
let has_push = compilerservice.has_method<List<s32>>("push")
# Returns: true
```

## Source Location

These functions provide source code location information for debugging and error reporting.

### get_line_number() -> sysuint
Returns the current line number in source code.

### get_column_number() -> sysuint
Returns the current column position in source code.

### get_file_name() -> Text
Returns the current source file name.

### get_caller_name() -> Text
Returns the name of the calling function.

### get_variable_name<T>(var: T) -> Text
Returns the variable name as it appears in source code.

```razorforge
let user_data = Person("John", 25)
let var_name = compilerservice.get_variable_name(user_data)
# Returns: "user_data"
```

## Module and Attributes

### get_current_module() -> Text
Returns the current module name.

### get_attributes<T>() -> List<Attribute>
Returns compile-time attributes attached to a type.

```razorforge
[Serializable, Debug]
record User { name: Text }

let attrs = compilerservice.get_attributes<User>()
# Returns: [Attribute("Serializable"), Attribute("Debug")]
```

# Reflection

Reflection provides **runtime type introspection** and **dynamic code generation**. It's optional in RazorForge (requires explicit import) but always available in Cake.

## Safety Model

- **RazorForge**: Opt-in via `import runtime/reflection` - enables codegen and runtime type manipulation
- **Cake**: Always available - everything inherits from CakeObject
- **Public only**: Reflection respects access modifiers - no private field/method access
- **Type safe**: All operations return proper types or throw exceptions

## Usage in RazorForge

```razorforge
import runtime/reflection  # Enables reflection + codegen

recipe inspect_object(obj: Entity) {
    let type_name = reflection.get_type_name(obj)
    let fields = reflection.get_serializable_fields(obj)

    display("Inspecting {type_name}:")
    for field in fields {
        let value = reflection.get_field_value(obj, field.name)
        display("  {field.name}: {value}")
    }
}
```

## Usage in Cake

```cake
import runtime/reflection

recipe inspect_anything(obj: CakeObject) {
    let type_name = reflection.get_type_name(obj)
    let methods = reflection.get_public_methods(obj)

    display("Object type: {type_name}")
    display("Available methods:")
    for method in methods {
        display("  {method.name}({method.parameters})")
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
    display("Same type")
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
protocol Drawable { recipe draw() }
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
Sets the value of a public field by name. The `!` indicates it can throw if the field doesn't exist or is the wrong type.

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
    display("Method: {method.name}")
    display("Returns: {method.return_type}")
    display("Parameters: {method.parameters}")
}
```

## Object Creation/Manipulation

### get_object_size(obj) -> Size
Returns the actual runtime size of an object in memory.

```razorforge
let size = reflection.get_object_size(person)
# Returns: Size(24) - actual memory footprint
```

## Serialization Support

Reflection provides built-in serialization capabilities for objects marked with appropriate attributes.

### get_serializable_fields(obj) -> List<Field>
Returns only fields marked as serializable (via `[Serializable]` attribute or public fields by default).

```razorforge
[Serializable]
entity User {
    public name: Text
    public email: Text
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

For dangerous runtime operations including ObjectHacker, Variant, and Mutant support, see the [Reality Bender](https://github.com/dj-lumiere/razorforge-lang/wiki/Reality-Bender) module.