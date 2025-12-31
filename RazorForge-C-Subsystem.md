# C Subsystem

## RazorForge C Interop

RazorForge provides minimal C interoperability for system programming. The design philosophy is to use RazorForge's own
types for numerics, with only essential C-specific types provided.

### CSubsystem Types

**Character and String Types** (wrapper records for type safety):

| Type     | Meaning                    | Implementation                                         |
|----------|----------------------------|--------------------------------------------------------|
| `CChar`  | Single `char`              | Alias for `Byte` (both are U8 wrappers)                |
| `CStr`   | Null-terminated `char*`    | `record CStr { ptr: UAddr }` (null-termination)        |
| `CWChar` | Single `wchar_t`           | `record CWChar { value: U16/U32 }` (platform-dep)      |
| `CWStr`  | Null-terminated `wchar_t*` | `record CWStr { ptr: UAddr }` (null-termination)       |
| `CVoid`  | Void marker                | `record CVoid { }` (use `Snatched<CVoid>` for `void*`) |

**C Integer Types** (type aliases for common C FFI patterns):

| Type         | Windows x64 | Linux/Unix x64 | Notes                             |
|--------------|-------------|----------------|-----------------------------------|
| `CSChar`     | S8          | S8             | C `signed char`                   |
| `CUChar`     | U8          | U8             | C `unsigned char`                 |
| `CInt`       | S32         | S32            | C `int` (32-bit everywhere)       |
| `CUInt`      | U32         | U32            | C `unsigned int`                  |
| `CLong`      | S32         | S64            | C `long` (platform-dependent!)    |
| `CULong`     | U32         | U64            | C `unsigned long`                 |
| `CLongLong`  | S64         | S64            | C `long long` (64-bit everywhere) |
| `CULongLong` | U64         | U64            | C `unsigned long long`            |

**Why wrapper records for char/string types?**

- Type safety: can't accidentally pass `U8` where `CChar` is expected
- Consistent design: all C interop types are distinct from RazorForge types
- Clear FFI boundaries: wrapper types mark data crossing the C/RazorForge boundary

**Why C integer aliases?**

- Match C function signatures more naturally in FFI declarations
- `CLong` handles platform differences automatically via `@config`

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

**Prefer fixed-width types when possible:**

For new code, prefer `<stdint.h>` fixed-width types which map directly to RazorForge types:

| C Type    | RazorForge | When to use                                                 |
|-----------|------------|-------------------------------------------------------------|
| `int32_t` | S32        | When you need exactly 32 bits                               |
| `int64_t` | S64        | When you need exactly 64 bits                               |
| `int`     | CInt       | When matching existing C API                                |
| `long`    | CLong      | When matching existing C API (careful: platform-dependent!) |

### Special Constants

| C Constant | RazorForge  | Notes                 |
|------------|-------------|-----------------------|
| `NULL`     | `C_NULLPTR` | Null pointer constant |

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

    if file == C_NULLPTR {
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
