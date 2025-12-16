# C Subsystem (FFI)

## RazorForge C Interop

RazorForge has comprehensive C interoperability for system programming.

### C Type Mappings

| C Type                   | RazorForge            | Meaning / Size                                     |
|:-------------------------|:----------------------|:---------------------------------------------------|
| **`void`**               | **`cvoid`**           | Empty / Generic type (0 bytes)                     |
| **`void*`**              | **`Snatched<cvoid>`** | Generic Raw Pointer                                |
| **`NULL`**               | **`cnullptr`**        | Null Pointer Constant                              |
| **`_Bool`**              | **`bool`**            | Standard Boolean (1 byte)                          |
| **`char`**               | **`cchar`**           | 8-bit Character (Text unit)                        |
| **`wchar_t`**            | **`cwchar`**          | Wide Character (Text unit)                         |
| **`signed char`**        | **`cschar`**          | 8-bit Signed Integer                               |
| **`unsigned char`**      | **`cuchar`**          | 8-bit Unsigned Integer (Byte)                      |
| **`short`**              | **`cshort`**          | 16-bit Signed Integer                              |
| **`unsigned short`**     | **`cushort`**         | 16-bit Unsigned Integer                            |
| **`int`**                | **`cint`**            | 32-bit Signed Integer                              |
| **`unsigned int`**       | **`cuint`**           | 32-bit Unsigned Integer                            |
| **`long`**               | **`clong`**           | **Platform Varies:** 32-bit (Win) / 64-bit (Linux) |
| **`unsigned long`**      | **`culong`**          | **Platform Varies:** 32-bit (Win) / 64-bit (Linux) |
| **`long long`**          | **`clonglong`**       | 64-bit Signed Integer                              |
| **`unsigned long long`** | **`culonglong`**      | 64-bit Unsigned Integer                            |
| **`float`**              | **`cfloat`**          | 32-bit IEEE Float                                  |
| **`double`**             | **`cdouble`**         | 64-bit IEEE Float                                  |
| **`T*`**                 | **`Snatched<T>`**     | **Raw Pointer** (Unsafe/Unmanaged)                 |
| **`intptr_t`**           | **`saddr`**           | Signed Pointer-Sized Integer                       |
| **`uintptr_t`**          | **`uaddr`**           | Unsigned Pointer-Sized Integer                     |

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
imported("C") {
    routine malloc(size: uaddr) -> Snatched<cvoid>
    routine free(ptr: Snatched<cvoid>)
    routine strlen(s: cstr) -> uaddr
    routine printf(fmt: cstr, ...) -> cint
}
```

### Creating C-Compatible Functions

```razorforge
@[no_mangle]
imported("C") routine razorforge_add(a: cint, b: cint) -> cint {
    return a + b
}
```

## Suflae C Interop

**Suflae cannot directly interface with C**.

To use C libraries from Suflae:

1. Create a RazorForge wrapper module
2. Import and call the RazorForge module from Suflae

Example:

```razorforge
# math_wrapper.rf
imported("C") {
    routine c_sqrt(x: f64) -> f64
}

public routine sqrt_wrapper(x: f64) -> f64 {
    return c_sqrt(x)
}
```

```suflae
# Using from Suflae
import razorforge_subsystem
import math_wrapper/{sqrt_wrapper}

routine calculate():
    let result = sqrt_wrapper(16.0)
```
