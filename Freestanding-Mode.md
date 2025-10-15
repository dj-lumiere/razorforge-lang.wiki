# The Declarative Runtime: A Guide to Bare-Metal RazorForge

While RazorForge provides a standard OS-symbiotic mode for building high-performance applications, its ultimate power
lies in its ability to operate on bare metal. This is achieved through the Declarative Runtime system—a powerful,
convention-based approach that allows a developer to define their own custom runtime environment.

This system is the final step on the "smooth gradient." It is the tool for "true systems programming," enabling the
creation of operating systems, firmware, and kernels.

## The Core Idea: The "Target" Convention

A RazorForge project signals its bare-metal nature by including a `target/` directory at its root. If this directory is
present, the build system enters a custom runtime mode. If not, it defaults to the standard mode, linking against the
OS.

The `target/` directory must contain a set of conventional files that, together, define the entire runtime environment.

## The Files of a Custom Runtime

To build a bare-metal program, you must provide a set of files inside the `target/` directory. The required files depend
on which memory spaces you configure. At minimum, you need `declare.toml`, `entry.rf`, and `panic.rf`. If you use the
`dynamic` space, you also need `dynamic.rf`.

### 1. The Blueprint: `target/declare.toml`

This file is the "master plan" for your hardware. It's a declarative TOML file where you define the physical memory map
and other core properties of your target system.

**Job:** To declare the `.code`, `.rodata` (read-only data), and custom memory sections like `.sram`. It also points to
the entry point routine.

```toml
# target/declare.toml

# Define the entry point for the program. The build system will ensure
# the boot process ultimately calls this routine.
entry_point = "_start"

# Define the physical memory layout of our hardware.
[memory.regions]
flash = { start = "0x08000000", size = "2mib", readonly = true }
sram = { start = "0x20000000", size = "512kib" }

# Map the standard code/data sections to our physical regions.
[memory.sections]
code = { region = "flash" }
rodata = { region = "flash" }

# Configure the three memory spaces of the RazorForge runtime.
[memory.spaces]
# 'temporary' space configuration (the scratchpad).
temporary = { region = "sram", size = "64kib", start = "0x20000000", grows_downward = "false" }
# 'persistent' space is required for global variables.
persistent = { region = "sram", size = "192kib", start = "0x20010000" }
# 'dynamic' space is required for 'entity' allocations.
dynamic = { region = "sram", size = "256kib", start = "0x20040000" }

# Advanced setup for persistent area. If you use this section, you must configure
# at least 'bss' and 'data'. Otherwise, the compiler automatically allocates them
# within the persistent region based on actual usage.
[memory.sections.persistent]
bss = { region = "sram", size = "96kib", start = "0x20010000" }
data = { region = "sram", size = "64kib", start = "0x20028000", load_from = "flash" }
noinit = { region = "sram", size = "32kib", start = "0x20038000" }  # Optional
```

**The Three Memory Spaces:**

RazorForge's declarative runtime organizes memory into three distinct spaces, each with a specific purpose:

1. **Temporary**—The "scratchpad." Fast, automatically managed storage for data with a temporary lifetime. This is the space for local variables, function call frames, and `record`s. Memory is automatically allocated and freed as routines are called and return. This space is **always required**.

2. **Persistent**—Storage for variables that persist for the lifetime of the program. This is the space for `global` declarations. This space is optional; if not defined, the `global` keyword is disabled.

3. **Dynamic**—Flexible, long-lived storage managed by you. This is where local `entity` instances are allocated. Your 
   custom
   allocator (defined in `target/dynamic.rf`) manages this space. This space is **optional** - if not defined (or if
   `persistent` is not defined), the `entity` keyword is disabled and will produce a compiler error.

Each space must be explicitly mapped to a physical memory region in your `declare.toml` file. By making these spaces
optional, RazorForge allows you to build extremely minimal systems—for example, a simple application might only define the `temporary` and `persistent` spaces, disabling heap allocation entirely.

### 2. The First Routine: `target/entry.rf`

This is where your RazorForge code begins. It must contain the routine specified as the `entry_point` in your
`declare.toml`.

**Job:** To provide the `_start` routine, the first line of high-level code that runs after the initial hardware setup.

```razorforge
# target/entry.rf

# This is the entry point specified in declare.toml.
# It is the first RazorForge routine to be executed.
@disable_name_mangling
@external("C")
routine _start() -> None { # This routine never returns

    # 1. Initialize the dynamic memory allocator (if it exists).
    dynamic.initialize()

    # 2. Call the main logic of our kernel or application.
    kernel_main()

    # 3. If main returns, halt the system.
    loop {}
}

routine kernel_main() {
    # ... your OS or application logic starts here ...
}
```

### 3. The Dynamic Memory Allocator: `target/dynamic.rf`

This is where your custom memory allocation logic for the **dynamic** space lives. This code must be written in a "core"
subset of RazorForge.

**Job:** To implement the heap allocator that manages the dynamic memory space. This is where `entity` instances are
allocated. **Note:** This file is only required if you define a `dynamic` section in `declare.toml`. If you don't need
heap allocation, you can omit both the `dynamic` section and this file.

**The "Core Subset" Rule:** This file (and any modules it imports) is compiled in a special mode. The compiler will
produce an error if this code attempts to use any feature that itself requires a heap allocation (e.g., creating an
entity or using a List). The allocator must be built using only primitive types, records, global variables, and direct
memory access inside `danger!` blocks.

```razorforge
# target/dynamic.rf

# A simple "bump" allocator implementation for the dynamic memory space.
# These globals live in the persistent space.
global next_free: sysuint = 0
global dynamic_end: sysuint = 0

# An initialization routine called from _start.
# Sets up the allocator to manage the "dynamic" section from declare.toml.
routine initialize() {
    next_free = 0x20040000  # Start of dynamic space from declare.toml
    dynamic_end  = 0x20080000  # End of dynamic space (256 KiB)
}

@[dynamic_allocator]
routine my_allocator(size: sysuint, align: sysuint) -> cptr<u8> {
    if next_free + size > dynamic_end {
        return cnull # Signal Out-of-Memory
    }
    let current_addr = next_free
    next_free += size
    return cptr<u8>(current_addr) 
}
```

### 4. The Crash Handler: `target/panic.rf`

This file defines what the system should do in the case of an unrecoverable error, such as running out of memory.

**Job:** To provide a `@[panic_handler]` routine that the compiler will automatically call on fatal errors.

```razorforge
# target/panic.rf

@[panic_handler]
routine on_fatal_error(message: Text8) -> None {
    # The developer's custom panic logic.
    # In a real system, this might blink an error LED,
    # write to a serial port, or reset the device.

    # For now, just halt the CPU.
    loop {}
}
```

## Conclusion

This declarative runtime system is the "first building block" for true systems programming. With just 3-4 simple files,
you have complete control over your bare-metal environment:

- `declare.toml` - Define your memory layout and configure the three memory spaces
- `entry.rf` - Write your entry point and main logic
- `dynamic.rf` - Implement your allocator (only if using `dynamic` space)
- `panic.rf` - Handle fatal errors

The three-space memory model (`temporary`, `persistent`, `dynamic`) provides flexibility: you can build minimal 
stack-only
systems for simple firmware, add `persistent` for `global` state, and enable `dynamic` when you need heap allocation. The
compiler enforces these constraints, disabling language features that would require unavailable memory spaces.

This is systems programming made declarative, explicit, and enjoyable.
