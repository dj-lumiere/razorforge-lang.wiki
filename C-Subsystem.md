# C Subsystem (FFI)

## RazorForge C Interop

RazorForge has comprehensive C interoperability for system programming.

### C Type Mappings

#### Basic Types

- `cptr<T>` - Pointer to T
- `ccptr<T>` - Const pointer to T
- `cvoid` - void (actually sysuint)
- `cnull` - NULL pointer
- `cbool` - C bool

#### Character Types

- `cchar`, `cschar`, `cuchar` - char types
- `cwchar` - wide char
- `cchar8`, `cchar16`, `cchar32` - UTF char types
- `ccchar`, `ccschar`, etc. - const versions

#### Numeric Types

- `cshort`, `cushort` - short types
- `cint`, `cuint` - int types
- `clong`, `culong` - long types
- `cll`, `cull` - long long types
- `cfloat`, `cdouble` - float, double
- `csptr`, `cuptr` - `intptr_t`, `uintptr_t`

#### Arrays

- `carray<T>` - C array
- `ccarray<T>` - Const C array

Note: Most C types are just aliases to `sysuint` internally.

#### Memory Allocation and Management

The `using` statement provides automatic memory management for C-allocated resources:

```razorforge
# Automatic heap allocation and cleanup
using get_heap(1024b) as heap_ptr {         # malloc(1024)
    # Use heap_ptr
    write_as<s32>(heap_ptr, 42)
}  # Automatically freed via use_logout

using get_stack(256b) as stack_ptr {        # alloca(256)
    # Use stack_ptr
}  # Stack automatically cleaned

# Custom C allocations with using
using c_malloc(100) as ptr {
    # ptr is automatically freed when leaving scope
    # c_free(ptr) is called automatically
}

# Managing C resources
using fopen("file.txt", "r") as file {
    # file is automatically closed when leaving scope
}
```

The `use_logout` function specifies the cleanup function to call when leaving the `using` block scope. This ensures
C-allocated memory is properly freed even if errors occur.


### Declaring External Functions

```razorforge
external "C" {
    recipe malloc(size: sysuint) -> cptr<cvoid>
    recipe free(ptr: cptr<cvoid>)
    recipe strlen(s: cptr<cchar>) -> sysuint
    recipe printf(fmt: ccptr<cchar>, ...) -> cint
}
```

### Creating C-Compatible Functions

```razorforge
#[no_mangle]
external "C" recipe razorforge_add(a: cint, b: cint) -> cint {
    return a + b
}
```

## Cake C Interop

**Cake cannot directly interface with C**, even in bitter mode.

To use C libraries from Cake:

1. Create a RazorForge wrapper module
2. Import and call the RazorForge module from Cake

Example:

```razorforge
# math_wrapper.rf
external "C" {
    recipe c_sqrt(x: f64) -> f64
}

public recipe sqrt_wrapper(x: f64) -> f64 {
    return c_sqrt(x)
}
```

```cake
# Using from Cake
import razorforge_subsystem
import math_wrapper/{sqrt_wrapper}

bitter recipe calculate():
    let result = sqrt_wrapper(16.0)
```