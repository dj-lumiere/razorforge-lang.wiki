# Runtime System

## Overview

The runtime provides essential services for both languages:

- **compilerservice** - Compile-time information and utilities
- **reflection** - Runtime type introspection (optional in RazorForge)
- **objecthacker** - Low-level object manipulation (danger!)
- **debug** - Debugging utilities

## Compiler Service

Compile-time information available at runtime:

### API

```razorforge
import runtime/compilerservice

# Type information
compilerservice.get_compile_type_name<T>() -> Text
compilerservice.field_names<T>() -> List<Text>
compilerservice.field_types<T>() -> List<Type>
compilerservice.field_count<T>() -> s32
compilerservice.size_of<T>() -> Size
compilerservice.align_of<T>() -> Size

# Method inspection
compilerservice.has_method<T>(name: Text) -> bool

# Source location
compilerservice.get_line_number() -> sysuint
compilerservice.get_column_number() -> sysuint
compilerservice.get_file_name() -> Text
compilerservice.get_caller_name() -> Text
compilerservice.get_variable_name<T>(var: T) -> Text

# Module and attributes
compilerservice.get_current_module() -> Text
compilerservice.get_attributes<T>() -> List<Attribute>
```

## Reflection

Runtime type introspection (optional in RazorForge, always available in Cake):

### API

```razorforge
import runtime/reflection  # Enables codegen in RazorForge

# Runtime type information
reflection.get_type_name(obj) -> Text
reflection.get_fields(obj) -> List<FieldInfo>     # Public only
reflection.set_field(target, new_value)           # Public only
reflection.get_methods(obj) -> List<recipe>         # Public only

# Code generation
reflection.generate_class!(Text) -> T()
reflection.generate_struct!(Text) -> T()
```

### Cake Usage

```cake
import runtime/reflection

recipe inspect(obj: CakeObject):
    let type_name = reflection.get_type_name(obj)
    write("Type: {type_name}")
    
    for field in reflection.get_fields(obj):
        write("Field: {field.name}")
```

## Debug Utilities

### API

```razorforge
import runtime/debug

# Stack traces
debug.stack_trace() -> List<Text>

# Assertions
debug.crash_if!(condition, message)

# Debugging
debug.breakpoint!()
```

## Object Hacker (Danger!)

Low-level object manipulation - use only in `danger!` blocks:

### API

```razorforge
import runtime/objecthacker

# Method invocation
objecthacker.call_method(obj, method, args)

# Vtable manipulation
objecthacker.get_vtable(obj) -> sysuint
objecthacker.set_vtable(obj, new_vtable)

# Field hacking
objecthacker.hack_object(obj, field_name, new_value)
objecthacker.find_field_by_name(obj, field_name) -> sysuint
```

### Usage Example

```razorforge
danger! {
    let obj = MyClass()
    
    # Hack private field
    objecthacker.hack_object(obj, "private_field", 42)
    
    # Call private method
    objecthacker.call_method(obj, "private_method", [arg1, arg2])
}
```