# Choosing Between RazorForge and Cake

## Quick Decision Guide

### Use Cake When:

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

- Building large applications (Cake for business logic, RazorForge for hot paths)
- Creating games (Cake for game logic, RazorForge for engine)
- System integration (Cake for orchestration, RazorForge for native interop)

## Use Case Comparison

| Need              | Cake                | RazorForge       |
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

| Feature                     | Cake Sweet | Cake Bitter | RazorForge Normal | RazorForge Danger | RazorForge Mayhem |
|-----------------------------|------------|-------------|-------------------|-------------------|-------------------|
| Core Application Features¹  | ✅          | ✅           | ✅                 | ✅                 | ✅                 |
| Performance Value Types²    | ❌          | ✅           | ✅                 | ✅                 | ✅                 |
| Explicit Systems Control³   | ❌          | ❌           | ✅                 | ✅                 | ✅                 |
| Unsafe Memory Manipulation⁴ | ❌          | ❌           | ❌                 | ✅                 | ✅                 |
| Arbitrary Code Execution⁵   | ❌          | ❌           | ❌                 | ❌                 | ✅                 |

Feature Group Details  
¹ Core Application Features: Includes arbitrary-precision math, collections, `Maybe<T>`/`Result<T>`, compiler service,
reflection, the default `Text`/`letter` (32 bit based) type, `Duration`/`MemorySize` literals, concurrency features, and 
file system API.
² Performance Value Types: Adds `record`s, fixed-size collections (`Array`, `BitArray`, `Chunk`, `ValueTuple`), and a
curated set of fixed-width numeric
types†.  
³ Explicit Systems Control: Unlocks manual token-based memory management
(Cake Sweet has automatic concurrency via `shared` keyword), variants, all fixed-width numeric types‡, 
SIMD, and
advanced compile-time features.  
⁴ Unsafe Memory Manipulation: Enables `mutant`, `chimera`, C FFI, custom allocators, and Object Hacker.  
⁵ Arbitrary Code Execution: Allows the use of `Metamorph` (for `eval`, `inject`, etc.) module and shell commands.

† `s32`, `s64`, `s128`, `u32`, `u64`, `u128`, `f32`, `f64`, `d128`  
‡ Includes system-dependent integer types like `syssint` and `sysuint`.
