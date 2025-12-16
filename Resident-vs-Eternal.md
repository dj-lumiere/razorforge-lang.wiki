# RazorForge `resident` vs Suflae `eternal`

## Overview

Both RazorForge and Suflae provide mechanisms for **application-wide singleton state**, but with fundamentally different
approaches that match each language's philosophy.

## The Scope Hierarchy

| Scope Level       | RazorForge | Suflae    | Purpose                              |
|-------------------|------------|-----------|--------------------------------------|
| **Entity-scoped** | `common`   | `common`  | Shared by all instances of an entity |
| **File-scoped**   | `global`   | `global`  | Accessible within one file/module    |
| **App-scoped**    | (Pattern)  | `eternal` | Application singleton                |

## Quick Comparison

| Aspect              | RazorForge `resident` + `global` | Suflae `eternal`                   |
|---------------------|----------------------------------|------------------------------------|
| **Keyword**         | `resident` type + `global var`   | `eternal TypeName:`                |
| **Declaration**     | Any file                         | Start file only                    |
| **Access Scope**    | File-scoped (needs import)       | Application-scoped (no import)     |
| **Thread Safety**   | Manual (SBRM or Shared wrapper)  | Automatic (actor model)            |
| **Size Constraint** | Fixed size (compile-time known)  | Dynamic (can use List, Dict, etc.) |
| **Memory Location** | Persistent or dynamic            | GC heap (immortal generation)      |
| **Lifetime**        | Program lifetime                 | Program lifetime (never GC'd)      |
| **Use Case**        | Systems, embedded, hardware      | Applications, services, web        |
| **Philosophy**      | "Sharp" - explicit control       | "Sweet" - automatic convenience    |

## RazorForge Pattern: `resident` + `global`

### Syntax

```razorforge
# Define a resident type
resident AppCore {
    var logger: SystemLogger
    let config: Config
    var metrics: MetricsBuffer
}

# Declare as global
global var APP_CORE = AppCore(
    logger: SystemLogger(...),
    config: Config(...),
    metrics: MetricsBuffer(...)
)
```

### Characteristics

**Fixed Size Requirement:**

```razorforge
resident AppCore {
    # ✅ OK - Fixed size types
    var logger: SystemLogger
    let config: Config
    var buffer: FixedList<u8, 1024>

    # ❌ CE: Cannot use dynamic types
    # messages: List<Text>  # Error: entity type in resident
    # cache: Dict<Text, Data>  # Error: entity type in resident
}
```

**File-Scoped Access:**

```razorforge
# core.rf
resident AppCore { ... }
global var APP_CORE = AppCore(...)

# handlers.rf
import core.APP_CORE  # Must import to use

routine handle_request() {
    hijacking APP_CORE.logger as log {
        log.write("Request received")
    }
}
```

**Manual Thread Safety:**

```razorforge
# Single-threaded: Direct SBRM access
global var APP_CORE = AppCore(...)

hijacking APP_CORE.logger as log {
    log.write("Event")
}

# Multi-threaded: Wrap in Shared at initialization
global var MT_CORE = AppCore(...).share(policy: Mutex)

seizing MT_CORE as core {
    core.logger.write("Event")
}
```

**Memory Behavior:**

- Lives in `persistent` memory space (global section)
- Fixed address (never moves)
- No GC overhead
- Stable for hardware FFI

### Use Cases

Perfect for:

- **Embedded systems** - No heap, fixed size required
- **Hardware drivers** - Need stable addresses for memory-mapped I/O
- **Real-time systems** - Predictable memory layout
- **Systems programming** - Explicit control over memory

Example:

```razorforge
resident HardwareUART {
    var tx_buffer: FixedList<u8, 256>
    var rx_buffer: FixedList<u8, 256>
    var baud_rate: u32
}

global var UART0 = HardwareUART(
    var tx_buffer: FixedList(),    var rx_buffer: FixedList(),    baud_rate: 115200
)

routine write_uart(data: ValueSlice<u8>) {
    hijacking UART0.tx_buffer as buf {
        buf.extend(data)
        trigger_hardware_send()
    }
}
```

## Suflae `eternal` Keyword

### Syntax

```suflae
# start.sf - must be in start file
eternal AppCore:
    logger: Logger
    config: Config
    metrics: Metrics

routine start():
    # Initialize eternal fields
    AppCore.logger = Logger()
    AppCore.config = load_config()
    AppCore.metrics = Metrics()
```

### Characteristics

**Dynamic Size Allowed:**

```suflae
eternal AppCore:
    # ✅ All dynamic types allowed
    logger: Logger
    messages: List<Text>  # Dynamic list
    cache: Dict<Text, User>  # Dynamic dict
    connections: Set<Connection>
```

**Application-Scoped Access:**

```suflae
# start.sf
eternal AppCore:
    logger: Logger
    request_count: Integer

# handlers.sf - No import needed!
routine handle_request():
    AppCore.logger.log("Request")  # Direct access
    AppCore.request_count += 1
```

**Automatic Thread Safety:**

```suflae
eternal AppCore:
    counter: Integer = 0

# Multiple tasks - safe automatically
for i in 0 to 100:
    spawn_task:
        AppCore.counter += 1  # Actor message - thread-safe

# Always correct - actor serializes all increments
show(AppCore.counter)  # Output: 100
```

**Memory Behavior:**

- Lives in GC heap (immortal generation)
- Never garbage collected
- Can move during compaction (not stable address)
- Actor model for concurrency

### Use Cases

Perfect for:

- **Web applications** - Logger, config, metrics
- **Service applications** - Global state, registries
- **CLI tools** - Application context, shared caches
- **Rapid development** - No manual thread safety

Example:

```suflae
eternal AppContext:
    logger: Logger
    db_pool: DatabasePool
    cache: Cache
    request_count: Integer = 0

routine start():
    AppContext.logger = Logger(level: LogLevel.INFO)
    AppContext.db_pool = DatabasePool(url: "postgres://...")
    AppContext.cache = Cache(max_size: 1000)

    serve(port: 8080)

routine handle_user_request(user_id: Integer):
    AppContext.logger.log(f"Fetching user {user_id}")
    AppContext.request_count += 1

    when AppContext.cache.get(f"user:{user_id}"):
        is None => pass
        else user => return user

    let user = AppContext.db_pool.query_user(user_id)
    AppContext.cache.set(f"user:{user_id}", user)
    return user
```

## Side-by-Side Examples

### Logger Singleton

**RazorForge:**

```razorforge
resident SystemLogger {
    var buffer: FixedList<u8, 4096>  # Fixed size
    var write_pos: u32

    routine write(msg: Text<letter8>) {
        # Manual buffer management
        danger! {
            let bytes = msg.as_bytes()
            me.buffer.extend_from_slice(bytes)
        }
        me.write_pos += msg.len() as u32
    }
}

global var LOGGER = SystemLogger(
    buffer: FixedList(),
    write_pos: 0
)

routine log_event(msg: Text<letter8>) {
    hijacking LOGGER as log {
        log.write(msg)
    }
}
```

**Suflae:**

```suflae
eternal AppCore:
    logger: Logger
    log_messages: List<Text> = []  # Dynamic list

routine start():
    AppCore.logger = Logger(level: LogLevel.INFO)

routine log_event(msg: Text):
    AppCore.logger.log(msg)  # Actor message
    AppCore.log_messages.append(msg)  # Dynamic, no size limit
```

### Metrics Tracking

**RazorForge:**

```razorforge
resident MetricsBuffer {
    var counters: FixedDict<Text<letter32>, u64, 32>  # Max 32 metrics
}

global var METRICS = MetricsBuffer(
    counters: FixedDict()
)

routine increment_metric(name: Text<letter32>) {
    hijacking METRICS.counters as c {
        when c.get_mut(name) {
            is None => c.insert(name, 1)
            else count => *count += 1
        }
    }
}
```

**Suflae:**

```suflae
eternal Metrics:
    counters: Dict<Text, Integer> = Dict()  # Unlimited metrics

routine increment_metric(name: Text):
    when Metrics.counters.get(name):
        is Some(count):
            Metrics.counters[name] = count + 1
        is None:
            Metrics.counters[name] = 1
```

## The Philosophical Difference

### RazorForge: "Make Programming Sharp Again"

**Build it yourself with primitives:**

```razorforge
# You choose:
resident AppCore { ... }  # Type
global var APP_CORE = ... # Scope
hijacking APP_CORE as ... { } # Access method
.share(policy: Mutex)     # Thread safety (if needed)
```

**Explicit control:**

- Fixed size (you decide the limits)
- SBRM (you control the scope)
- Manual thread safety (you choose the policy)
- Import required (explicit dependencies)

**Benefits:**

- Full control over memory layout
- Predictable performance
- Works on bare metal
- Clear about costs

### Suflae: "Make Programming Sweet Again"

**Common patterns are built-in:**

```suflae
# Language provides:
eternal AppCore:        # Type + scope + singleton
    field: Type         # Direct access (actor messages)
                        # Thread-safe automatically
                        # Accessible everywhere
```

**Automatic convenience:**

- Dynamic size (no artificial limits)
- Actor model (automatic serialization)
- Built-in thread safety (no manual locking)
- No imports (accessible everywhere)

**Benefits:**

- Rapid development
- Less boilerplate
- Fewer bugs (automatic safety)
- Simple mental model

## The Smooth Gradient

Despite the differences, the **concept** is the same: **application-wide singleton state**.

### Learning Path: Suflae → RazorForge

1. **Understand `eternal`** - App singleton with actor model
2. **Learn the constraints** - Fixed size, SBRM, manual thread safety
3. **Build the pattern** - `resident` + `global var` + access methods
4. **Gain precision** - Explicit control over every aspect

### Learning Path: RazorForge → Suflae

1. **Understand `resident` + `global`** - App singleton with SBRM
2. **Remove constraints** - No fixed size, no manual locking
3. **Use `eternal`** - Built-in pattern
4. **Gain convenience** - Automatic thread safety, dynamic collections

## When to Use Which

### Use RazorForge `resident` When:

- ✅ Building embedded/freestanding systems
- ✅ Need fixed-size guarantees
- ✅ Require stable memory addresses
- ✅ Writing hardware drivers
- ✅ Need predictable memory layout
- ✅ Want explicit control over thread safety
- ✅ Working on bare metal (KBs of RAM)

### Use Suflae `eternal` When:

- ✅ Building web applications or services
- ✅ Need dynamic collections in global state
- ✅ Want automatic thread safety
- ✅ Prefer rapid development
- ✅ Don't need stable memory addresses
- ✅ Have GC-managed memory
- ✅ Working on modern systems (GBs of RAM)

## Conclusion

Both approaches solve the same problem (application singletons) in ways that match their language's philosophy:

**RazorForge:**

- Explicit primitives (`resident`, `global`, SBRM)
- Manual composition
- Maximum control
- Systems programming focus

**Suflae:**

- Built-in feature (`eternal`)
- Automatic safety
- Rapid development
- Application programming focus

The **smooth gradient** works because developers understand the underlying concept, just with different implementations.

## See Also

- [RazorForge Residents](RazorForge-Residents.md)—Complete `resident` documentation
- [Suflae Eternal](Suflae-Eternal.md)—Complete `eternal` documentation
- [RazorForge Memory Model](RazorForge-Memory-Model.md)—Memory spaces and SBRM
- [Suflae Concurrency Model](Suflae-Concurrency-Model.md)—Actor model details
- [Philosophy](Philosophy.md)—Language design principles
