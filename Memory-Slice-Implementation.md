# RazorForge Memory Slice Implementation

This document describes the complete implementation of memory slices in the RazorForge compiler, including parsing, AST
representation, semantic analysis, LLVM code generation, and native runtime integration.

## Overview

Memory slices provide low-level memory management capabilities in RazorForge, enabling direct control over dynamic and
temporary memory allocation while maintaining type safety through the compiler's static analysis.

### Key Features

- **DynamicSlice**: Dynamic memory buffers with manual lifetime control
- **TemporarySlice**: Temporary memory buffers with automatic cleanup
- **Generic Operations**: Type-safe read/write operations with `read<T>!()` and `write<T>!()`
- **Memory Operations**: Size queries, address access, sub-slicing, and wrapper integration
- **Danger Zone**: Unsafe operations for low-level memory manipulation
- **Native Runtime**: C-based runtime providing allocation and memory operations

## Architecture

### 1. Language Syntax

#### Slice Constructors

```razorforge
var dynamic_buffer = DynamicSlice(64B)    # 64 bytes dynamically allocated
var temp_buffer = TemporarySlice(32B)     # 32 bytes temporary allocation
```

#### Generic Methods

```razorforge
buffer.write<s32>!(0, 42)          # Write s32 value at offset 0
let value = buffer.read<s32>!(0)   # Read s32 value from offset 0
```

#### Memory Operations

```razorforge
let size = buffer.size!()          # Get allocated size
let addr = buffer.address!()       # Get memory address
let valid = buffer.is_valid!()     # Check if valid
let ptr = buffer.unsafe_ptr!(8)    # Get unsafe pointer at offset
let sub = buffer.slice!(4, 16)     # Create sub-slice
```

#### Wrapper Type Integration

```razorforge
hijacking buffer as h {             # Exclusive scoped access
    # Use h here
}
let retained = buffer.retain()     # Single-threaded RC
```

#### Danger Zone Operations

```razorforge
danger! {
    let addr = 0xDEADBEEF
    write_as<s32>!(addr, 999)
    let value = read_as<s32>!(addr)
    let obj_addr = address_of!(some_object)
}
```

### 2. Compiler Implementation

#### Parser Updates (`src/Parser/RazorForgeParser.cs`)

**Added Support For:**

- External function declarations: `external routine func_name!() -> type`
- Danger blocks: `danger! { ... }`
- Slice constructors: `DynamicSlice(size)`, `TemporarySlice(size)`
- Generic method calls: `obj.method<T>!(args)`
- Memory operations: `obj.operation!(args)`

**Key Parser Methods:**

```csharp
private ExternalDeclaration ParseExternalDeclaration()
private DangerStatement ParseDangerStatement()
private SliceConstructorExpression ParseSliceConstructor()
```

#### AST Nodes (`src/AST/`)

**New Expression Types:**

- `SliceConstructorExpression`: Memory slice creation
- `GenericMethodCallExpression`: Generic method calls with type arguments
- `GenericMemberExpression`: Generic member access
- `MemoryOperationExpression`: Memory operations with `!` syntax

**New Statement Types:**

- `DangerStatement`: Unsafe code blocks

**New Declaration Types:**

- `ExternalDeclaration`: Native function declarations

**Visitor Pattern Integration:**
All new nodes implement the visitor pattern for traversal and transformation.

#### Semantic Analysis (`src/Analysis/SemanticAnalyzer.cs`)

**Memory Slice Validation:**

- Type checking for slice constructors (size must be `sysuint`)
- Generic method validation (`read<T>!`, `write<T>!` with proper types)
- Memory operation validation (correct argument counts and types)
- Integration with memory model for wrapper type operations

**Key Validation Methods:**

```csharp
private object? ValidateSliceGenericMethod(GenericMethodCallExpression node, TypeInfo sliceType)
private object? ValidateSliceMemoryOperation(MemoryOperationExpression node, TypeInfo sliceType)
private object? HandleMemoryModelOperation(MemoryOperationExpression node, TypeInfo sliceType)
```

**Safety Checks:**

- Offset parameters must be `sysuint` type
- Generic type arguments must match value types
- Memory operations validate argument counts
- Danger block tracking for unsafe operations

#### LLVM Code Generation (`src/CodeGen/LLVMCodeGenerator.cs`)

**Generated LLVM IR:**

```llvm
; Slice constructors
%temp1 = call ptr @dynamic_alloc(i64 %size)
%temp2 = call ptr @temporary_alloc(i64 %size)

; Generic methods
%temp3 = call i32 @memory_read_s32(ptr %buffer, i64 %offset)
call void @memory_write_s32(ptr %buffer, i64 %offset, i32 %value)

; Memory operations
%temp4 = call i64 @slice_size(ptr %buffer)
%temp5 = call i64 @slice_address(ptr %buffer)
%temp6 = call ptr @slice_subslice(ptr %buffer, i64 %offset, i64 %bytes)
```

**Type Mapping:**

```csharp
private string MapRazorForgeTypeToLLVM(string razorForgeType)
{
    return razorForgeType switch
    {
        "s32" => "i32",
        "s64" => "i64",
        "f32" => "float",
        "f64" => "double",
        "sysuint" => "i64",
        "DynamicSlice" or "TemporarySlice" => "ptr",
        // ... more mappings
    };
}
```

### 3. Native Runtime (`native/runtime/memory.c`)

**Core Functions:**

```c
sysuint dynamic_alloc(sysuint bytes);        // Dynamic allocation
sysuint temporary_alloc(sysuint bytes);      // Temporary allocation (LLVM alloca)
void dynamic_free(sysuint address);          // Dynamic deallocation
sysuint dynamic_realloc(sysuint address, sysuint new_bytes);  // Reallocation
void memory_copy(sysuint src, sysuint dst, sysuint bytes); // Memory copy
```

**Slice Operations:**

```c
sysuint slice_size(void* slice);             // Get slice size
sysuint slice_address(void* slice);          // Get slice address
bool slice_is_valid(void* slice);            // Check validity
sysuint slice_unsafe_ptr(void* slice, sysuint offset);  // Unsafe pointer
void* slice_subslice(void* slice, sysuint offset, sysuint bytes);  // Sub-slice
```

**Danger Zone Operations:**

```c
void read_as_bytes(sysuint address, void* output, sysuint bytes);
void write_as_bytes(sysuint address, const void* input, sysuint bytes);
void volatile_read_bytes(sysuint address, void* output, sysuint bytes);
void volatile_write_bytes(sysuint address, const void* input, sysuint bytes);
sysuint address_of(const void* object);
void invalidate_memory(sysuint address);
```

### 4. Build System Integration

**CMake Configuration (`native/CMakeLists.txt`):**

```cmake
add_library(razorforge_math SHARED
    runtime/runtime.c
    runtime/memory.c    # Added memory runtime
    runtime/i8.c
    runtime/i16.c
    runtime/math_wrapper.c
)
```

**MSBuild Integration (`RazorForge.csproj`):**

```xml
<Target Name="BuildNativeLibraries" BeforeTargets="BeforeBuild">
  <Exec Command="$(MSBuildProjectDirectory)\native\build.bat" />
</Target>
```

## Memory Safety Features

### Static Analysis

- **Type Safety**: All memory operations are type-checked at compile time
- **Bounds Checking**: Slice operations validate offset and size parameters
- **Memory Model Integration**: Wrapper types enforce ownership rules
- **External Validation**: External function signatures must match usage

### Runtime Safety

- **Bounds Checking**: Runtime validation of memory access within slice bounds
- **Null Pointer Protection**: Invalid addresses detected and handled
- **Allocation Tracking**: Memory allocation and deallocation properly managed
- **Error Reporting**: Clear error messages for memory violations

### Danger Zone Restrictions

- **Explicit Opt-in**: Unsafe operations only available in `danger!` blocks
- **Compiler Warnings**: Danger blocks generate warnings about unsafe operations
- **Limited Scope**: Unsafe operations cannot escape danger block boundaries
- **Clear Documentation**: Danger operations clearly marked and documented

## Testing

### Integration Tests (`tests/compiler_integration_test.rf`)

Complete end-to-end test covering:

- Slice constructor parsing and compilation
- Generic method calls
- Memory operations
- External function integration
- Danger block operations
- Wrapper type operations
- Complex memory management scenarios

### Unit Tests (`tests/CompilerIntegrationTests.cs`)

C# unit tests covering:

- Parser functionality for new syntax
- AST node creation and traversal
- Semantic analysis validation
- LLVM code generation
- Error handling and edge cases

### Example Output

```
RazorForge Compiler Integration Test Suite
==========================================
Testing: Parser → AST → Semantic Analysis → LLVM IR → Native Runtime
==========================================

=== Testing Slice Constructors ===
DynamicSlice created with size: 128
TemporarySlice created with size: 64
Slice constructor test completed

=== Testing Generic Methods ===
Read s32 values: 42, 100
Read f32 value: 3.14
Generic method test completed

...

🎉 RazorForge Memory Slice Integration Complete! 🎉
```

## Performance Characteristics

### Compile-Time

- **Parsing**: Minimal overhead for new syntax constructs
- **Analysis**: Type checking adds negligible compilation time
- **Code Generation**: Direct LLVM IR emission, no interpretation overhead

### Runtime

- **Memory Allocation**: Direct calls to system malloc/free for dynamic slices or LLVM alloca for temporary slices
- **Type Operations**: Zero-overhead abstractions, no runtime type information
- **Bounds Checking**: Optional runtime checks for safety vs performance trade-offs
- **Generic Methods**: Monomorphized at compile time, no runtime overhead

## Future Enhancements

### Planned Features

1. **Automatic Bounds Checking**: Compiler-inserted bounds checks for all operations
2. **Memory Pool Integration**: Custom allocators for performance-critical code
3. **SIMD Operations**: Vector operations on memory slices
4. **Cross-Platform Support**: ARM, RISC-V, and other architectures
5. **Debugging Integration**: Source-level debugging with memory slice visualization

### Optimization Opportunities

1. **Dead Code Elimination**: Remove unused slice operations
2. **Bounds Check Elimination**: Remove redundant bounds checks
3. **Memory Coalescing**: Combine adjacent memory operations
4. **Escape Analysis**: Use temporary slices for dynamic slices that don't escape scope

## Conclusion

The RazorForge memory slice implementation provides a complete solution for low-level memory management while
maintaining the safety and performance characteristics of the language. The integration spans the entire compiler
pipeline from parsing to native code generation, providing a robust foundation for systems programming in RazorForge.

The implementation demonstrates:

- **Complete Language Integration**: Seamless syntax and semantics
- **Type Safety**: Compile-time validation with runtime safety nets
- **Performance**: Zero-overhead abstractions with direct native calls
- **Extensibility**: Clean architecture supporting future enhancements
- **Testing**: Comprehensive coverage ensuring reliability

This memory slice system enables RazorForge to compete with systems languages like Rust and C++ while maintaining its
unique approach to memory safety and developer ergonomics.
