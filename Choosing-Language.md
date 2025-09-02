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

## Feature Comparison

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