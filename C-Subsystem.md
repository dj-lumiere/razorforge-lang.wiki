# C Subsystem (FFI)

## RazorForge C Interop

RazorForge has comprehensive C interoperability for system programming.

### C Type Mappings

#### Basic Types

- `cptr<T>` - Pointer to T
- `ccptr<T>` - Const pointer to T
- `cvoid` - void (actually usys)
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
- `f32`, `f64` - float, double

#### Arrays

- `carray<T>` - C array
- `ccarray<T>` - Const C array

Note: Most C types are just aliases to `usys` internally.

### Memory Operations

#### Reading and Writing Memory

```razorforge
# Read from address
let value = read_as<i32>(address)           # *(i32*)addr
let vol = volatile_read<i32>(address)       # *(volatile i32*)addr

# Write to address  
write_as<i32>(address, 42)                  # *(i32*)addr = 42
volatile_write<i32>(address, 42)            # *(volatile i32*)addr = 42

# Drop memory
drop<T>(value)                              # Force drop, free(value)
```

#### Type Punning

```razorforge
# Get address of object as different pointer type
let int_val: i32 = 42
let ptr = obtain_as<u32>(int_val)             # (u32*)&int_val

# Dereference pointer as different type
let float_ptr: cptr<f32> = get_some_ptr()
let as_int = reveal_as<i32>(float_ptr)      # *(i32*)float_ptr
```

#### Memory Allocation and Management

The `using` statement provides automatic memory management for C-allocated resources:

```razorforge
# Automatic heap allocation and cleanup
using get_heap(1024b) as heap_ptr {         # malloc(1024)
    # Use heap_ptr
    write_as<i32>(heap_ptr, 42)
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
using fopen(''file.txt'', ''r'') as file{
    # file is automatically closed when leaving scope
}
```

The `use_logout` function specifies the cleanup function to call when leaving the `using` block scope. This ensures
C-allocated memory is properly freed even if errors occur.

#### Getting Addresses

```razorforge
let obj = MyStruct { x: 10, y: 20 }
let address = addr_of(obj)                  # &obj as usys
```

### Declaring External Functions

```razorforge
extern ''C'' {
    func malloc(size: usys) -> cptr<cvoid>
    func free(ptr: cptr<cvoid>)
    func strlen(s: cptr<cchar>) -> usys
    func printf(fmt: ccptr<cchar>, ...) -> cint
}
```

### Creating C-Compatible Functions

```razorforge
#[no_mangle]
extern ''C'' func razorforge_add(a: cint, b: cint) -> cint {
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
extern ''C'' {
    func c_sqrt(x: f64) -> f64
}

public func sqrt_wrapper(x: f64) -> f64 {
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