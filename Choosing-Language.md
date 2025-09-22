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

| Feature                             | Cake Sweet | Cake Bitter | RazorForge Normal | RazorForge Danger | RazorForge Mayhem |
|-------------------------------------|------------|-------------|-------------------|-------------------|-------------------|
| Arbitrary Precision Math            | Supported  | Supported   | Supported         | Supported         | Supported         |
| Collections                         | Supported  | Supported   | Supported         | Supported         | Supported         |
| `Maybe<T>`, `Result<T>`             | Supported  | Supported   | Supported         | Supported         | Supported         |
| CompilerService                     | Supported  | Supported   | Supported         | Supported         | Supported         |
| Reflection                          | Supported  | Supported   | Opt-in            | Opt-in            | Opt-in            |
| Text, letter                        | Supported  | Supported   | Supported         | Supported         | Supported         |
| Duration/MemorySize literal         | Supported  | Supported   | Supported         | Supported         | Supported         |
| record                              | -          | Supported   | Supported         | Supported         | Supported         |
| Array, BitArray, Chunk, ValueTuple  | -          | Supported   | Supported         | Supported         | Supported         |
| selected fixed width numeral types† | -          | Supported   | Supported         | Supported         | Supported         |
| variant                             | -          | -           | Supported         | Supported         | Supported         |
| Text8, Text16, letter8, letter16    | -          | -           | Supported         | Supported         | Supported         |
| memory management by token          | -          | -           | Supported         | Supported         | Supported         |
| SIMD Intrinsics                     | -          | -           | Supported         | Supported         | Supported         |
| Compile Time Function Evaluation    | -          | -           | Supported         | Supported         | Supported         |
| CTFE with preset time and memory    | -          | -           | Supported         | Supported         | Supported         |
| full fixed width numeral types      | -          | -           | Supported         | Supported         | Supported         |
| system dependent integer types‡     | -          | -           | Supported         | Supported         | Supported         |
| Custom allocator support            | -          | -           | -                 | Supported         | Supported         |
| Object Hacker                       | -          | -           | -                 | Supported         | Supported         |
| chimera                             | -          | -           | -                 | Supported         | Supported         |
| mutant                              | -          | -           | -                 | Supported         | Supported         |
| C FFI                               | -          | -           | -                 | Supported         | Supported         |
| raw memory type                     | -          | -           | -                 | Supported         | Supported         |
| Metamorph                           | -          | -           | -                 | -                 | Supported         |
| shell commanding                    | -          | -           | -                 | -                 | Supported         |

† s32, s64, s128, u32, u64, u128, f32, f64, f128, d32, d64, d128
‡ syssint, sysuint
