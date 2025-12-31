# C Subsystem

## RazorForge C Interop

RazorForge provides minimal C interoperability for system programming. The design philosophy is to use RazorForge's own
types for numerics, with only essential C-specific types provided.

### CSubsystem Types (5 Types Only)

| Type     | Meaning                    | Implementation                           |
|----------|----------------------------|------------------------------------------|
| `CChar`  | Single `char`              | `@intrinsic.c_char` (i8)                 |
| `CStr`   | Null-terminated `char*`    | Has null-termination contract            |
| `CWChar` | Single `wchar_t`           | `@intrinsic.c_wchar` (i16 Win, i32 Unix) |
| `CWStr`  | Null-terminated `wchar_t*` | Has null-termination contract            |
| `CVoid`  | Void marker                | Use `Snatched<CVoid>` for `void*`        |

### Pointer Relationships

| RazorForge Type    | C Equivalent | Notes                                |
|--------------------|--------------|--------------------------------------|
| `Snatched<CChar>`  | `char*`      | Raw pointer, no null guarantee       |
| `CStr`             | `char*`      | Null-terminated string contract      |
| `Snatched<CWChar>` | `wchar_t*`   | Raw pointer, no null guarantee       |
| `CWStr`            | `wchar_t*`   | Null-terminated wide string contract |
| `Snatched<CVoid>`  | `void*`      | Opaque pointer                       |
| `Snatched<T>`      | `T*`         | Raw pointer to any type              |

### Numeric Type Mapping

**Use RazorForge types directly for numeric FFI:**

| C Type      | RazorForge | Notes                  |
|-------------|------------|------------------------|
| `int32_t`   | S32        | Exact match            |
| `uint32_t`  | U32        | Exact match            |
| `int64_t`   | S64        | Exact match            |
| `uint64_t`  | U64        | Exact match            |
| `size_t`    | UAddr      | Platform address-width |
| `intptr_t`  | SAddr      | Platform address-width |
| `uintptr_t` | UAddr      | Platform address-width |
| `float`     | F32        | Exact match            |
| `double`    | F64        | Exact match            |
| `_Bool`     | Bool       | Standard boolean       |

**Why no CInt, CLong, etc.?**

C's type sizes are NOT guaranteed:

- `int` could be 16, 32, or 64 bits depending on platform
- `long` is 32-bit on Windows x64, 64-bit on Linux x64

Modern C code uses `<stdint.h>` fixed-width types (`int32_t`, `int64_t`), which map directly to RazorForge's S32, S64,
etc. If you need platform-specific C types, use `@config` conditional compilation.

### Special Constants

| C Constant | RazorForge   | Notes                 |
|------------|--------------|-----------------------|
| `NULL`     | `C_NULL_PTR` | Null pointer constant |

---

## Declaring External Functions

```razorforge
imported("C") {
    routine malloc(size: UAddr) -> Snatched<CVoid>
    routine free(ptr: Snatched<CVoid>)
    routine strlen(s: CStr) -> UAddr
    routine printf(fmt: CStr, ...) -> S32
}
```

---

## Memory Allocation and Management

The `using` statement provides automatic memory management for C-allocated resources:

```razorforge
# Automatic heap allocation and cleanup
using get_heap(1024b) as heap_ptr {         # malloc(1024)
    # Use heap_ptr
    write_as<S32>(heap_ptr, 42)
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

---

## Creating C-Compatible Functions

```razorforge
@[no_mangle]
imported("C") routine razorforge_add(a: S32, b: S32) -> S32 {
    return a + b
}
```

---

## Suflae C Interop

**Suflae cannot directly interface with C**.

To use C libraries from Suflae:

1. Create a RazorForge wrapper module
2. Import and call the RazorForge module from Suflae

Example:

```razorforge
# math_wrapper.rf
imported("C") {
    routine c_sqrt(x: F64) -> F64
}

public routine sqrt_wrapper(x: F64) -> F64 {
    return c_sqrt(x)
}
```

```suflae
# Using from Suflae
import razorforge_subsystem
import math_wrapper.sqrt_wrapper

routine calculate():
    let result = sqrt_wrapper(16.0)
```

---

## Example: Complete C Interop

```razorforge
namespace CInteropExample

imported("C") {
    routine fopen(path: CStr, mode: CStr) -> Snatched<CVoid>
    routine fclose(file: Snatched<CVoid>) -> S32
    routine fread(buffer: Snatched<CVoid>, size: UAddr, count: UAddr, file: Snatched<CVoid>) -> UAddr
    routine fwrite(buffer: Snatched<CVoid>, size: UAddr, count: UAddr, file: Snatched<CVoid>) -> UAddr
}

public routine read_file!(path: Text) -> Bytes {
    let c_path = CStr(path)
    let file = fopen(c_path, CStr("rb"))

    if file == C_NULL_PTR {
        throw FileNotFoundError(path: path)
    }

    # Read file contents...

    fclose(file)
    return buffer
}
```

---

## See Also

- [RazorForge Memory Model](RazorForge-Memory-Model.md)
- [RazorForge Danger Blocks](RazorForge-Danger-Blocks.md)
