# Choosing Between RazorForge and Suflae

## Quick Decision Guide

### Use Suflae When:

- Building web applications
- Writing scripts or tools
- Prototyping ideas quickly
- Teaching programming
- Processing data
- Building CLI applications
- Working with REST APIs
- You want to "just get things done"

### Use RazorForge When:

- Writing device drivers
- Building game engines
- Creating embedded systems
- Implementing network protocols
- Building high-frequency trading systems
- Writing operating systems
- Creating performance-critical libraries
- You need predictable memory usage

### Use Both When:

- Building large applications (Suflae for business logic, RazorForge for hot paths)
- Creating games (Suflae for game logic, RazorForge for engine)
- System integration (Suflae for orchestration, RazorForge for native interop)

## Use Case Comparison

| Need              | Suflae              | RazorForge       |
|-------------------|---------------------|------------------|
| Quick prototyping | ✅ Excellent         | ❌ Too verbose    |
| Memory control    | ❌ Automatic only    | ✅ Full control   |
| Real-time systems | ❌ GC pauses         | ✅ Predictable    |
| Web services      | ✅ Perfect fit       | ⚠️ Overkill      |
| Game engines      | ⚠️ Too slow         | ✅ Ideal          |
| Data science      | ✅ Great             | ⚠️ Too low-level |
| Embedded systems  | ❌ Too heavy         | ✅ Perfect        |
| Teaching          | ✅ Beginner-friendly | ❌ Too complex    |

## Feature Comparison

| Feature                     | Suflae | RazorForge Normal | RazorForge Danger |
|-----------------------------|--------|-------------------|-------------------|
| Core Application Features¹  | ✅      | ✅                 | ✅                 |
| Performance Value Types²    | ✅³     | ✅                 | ✅                 |
| Explicit Systems Control⁴   | ❌      | ✅                 | ✅                 |
| Unsafe Memory Manipulation⁵ | ❌      | ❌                 | ✅                 |

Feature Group Details  
¹ Core Application Features: Includes arbitrary-precision math, collections, `Maybe<T>`/`Result<T>`,
compiler service, reflection, the default `Text`/`letter` (32-bit) type, `Duration`/`MemorySize` literals,
concurrency features (with automatic `shared` keyword in Suflae), and file system API.

² Performance Value Types: `record`s, fixed-size collections (`Array`, `BitArray`, `ValueList`, `ValueTuple`),
and fixed-width numeric types†.

³ In Suflae, these features are opt-in via explicit imports (e.g., `import std/numerics/{s32, f64}`).

⁴ Explicit Systems Control: Manual token-based memory management (`hijack!`, `share!`, `thread_share!`),
all fixed-width numeric types‡, SIMD, and advanced compile-time features.

⁵ Unsafe Memory Manipulation: Enables `mutant`, C FFI, custom allocators, ObjectHacker, and
Metamorph (`eval`, code injection).

† Common fixed-width types: `s32`, `s64`, `s128`, `u32`, `u64`, `u128`, `f32`, `f64`, `d128`  
‡ Includes system-dependent integer types like `syssint` and `sysuint`.
