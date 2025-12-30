# Memory Size Literals in RazorForge

## Overview

RazorForge supports memory size literals for expressing sizes in a human-readable way. These literals cover both
binary (base-2) and decimal (base-10) Byte units.

## Supported Units

### Byte Units

| Literal | Name     | Value               | Type    |
|---------|----------|---------------------|---------|
| `b`     | Byte     | 1 Byte              | Base    |
| `kb`    | Kilobyte | 1,000 bytes         | Decimal |
| `kib`   | Kibibyte | 1,024 bytes         | Binary  |
| `mb`    | Megabyte | 1,000,000 bytes     | Decimal |
| `mib`   | Mebibyte | 1,048,576 bytes     | Binary  |
| `gb`    | Gigabyte | 1,000,000,000 bytes | Decimal |
| `gib`   | Gibibyte | 1,073,741,824 bytes | Binary  |

For larger sizes (terabytes, petabytes), use the `MemorySize` type constructors:

```razorforge
let large = MemorySize.terabytes(4)      # 4 TB
let huge = MemorySize.tebibytes(2)       # 2 TiB
let massive = MemorySize.petabytes(1)    # 1 PB
```

## Basic Usage

```razorforge
let size = 100b        # 100 bytes
let buffer = 256b      # 256 bytes
let cache = 64kib      # 64 kibibytes (65,536 bytes)
let heap = 100mib      # 100 mebibytes
```

## Usage Examples

### Memory Allocation

```razorforge
using get_heap(8kib) as buffer {          # 8,192 bytes
    # Use buffer
}  # Automatically freed

using get_stack(256b) as temp {           # 256 bytes on stack
    # Use temp
}

let large_buffer = get_heap(100mib)       # 104,857,600 bytes
let network_buffer = get_heap(64kb)       # 64,000 bytes (decimal)
```

### Size Calculations

```razorforge
# Calculate total memory needed
let per_element = 32b
let num_elements = 1000
let total = per_element * num_elements    # 32,000 bytes

# Or use literals directly
let cache_line = 64b
let num_lines = 1024
let cache_size = cache_line * num_lines   # 64 KiB
```

### Conditional Allocation

```razorforge
routine allocate_appropriate(size: MemorySize) -> Snatched<Byte> {
    if size < 1kib {
        return get_stack(size)             # Small: use stack
    } else if size < 1mib {
        return get_heap(size)              # Medium: use heap
    } else {
        return get_large_pages(size)       # Large: use huge pages
    }
}
```

## Type System

Memory size literals create a `MemorySize` type that can be used in calculations:

```razorforge
let a: MemorySize = 100mb
let b: MemorySize = 50mb
let total = a + b                         # 150mb

let pages = 1gib / 4kib                   # 262,144 pages
```

## Common Conversions

```razorforge
# Convert between units
let kb_size = 1024b.kb_size()                   # 1.024 kb (decimal)
let kib_size = 1024b.kib_size()                 # 1 kib (binary)

let mb_in_bytes = 1mb.byte_size()               # 1,000,000
let mib_in_bytes = 1mib.byte_size()             # 1,048,576
```

## Binary vs. Decimal

- **Binary (KiB, MiB, GiB)**: Used for RAM, cache, file systems (powers of 1024)
- **Decimal (KB, MB, GB)**: Used for network speeds, disk manufacturers (powers of 1000)

### Example of the Difference

```razorforge
let ram_size = 8gib           # 8,589,934,592 bytes (8 × 1024³)
let disk_size = 8gb           # 8,000,000,000 bytes (8 × 1000³)
let difference = ram_size - disk_size  # 589,934,592 bytes (~590 MB)
```

## Best Practices

1. **Use binary units (KiB, MiB, GiB) for**:
    - Memory allocation
    - Cache sizes
    - Buffer sizes
    - File system operations

2. **Use decimal units (KB, MB, GB) for**:
    - User-facing storage sizes
    - Network-related calculations

3. **Always use the appropriate unit**:
   ```razorforge
   # Good
   let cache = 64kib          # Clear it's binary
   let buffer = 4mib          # Common buffer size

   # Confusing
   let cache = 65536b         # What unit system?
   ```

4. **Be consistent within a module**:
   Don't mix binary and decimal units unless necessary for the domain.

## Platform Considerations

```razorforge
# Get platform-specific sizes
let page_size = Runtime/CompilerService.page_size()      # Usually 4kib
let cache_line = Runtime/CompilerService.cache_line()    # Usually 64b
let word_size = Runtime/CompilerService.word_size()      # 4b or 8b

# Align allocations
let aligned_size = (size + page_size - 1) / page_size * page_size
```

## Removed Units

The following units are **not supported** as literals. Use constructors when needed:

| Category    | Removed                                           | Use Instead                                  |
|-------------|---------------------------------------------------|----------------------------------------------|
| Bits        | `kbit`, `kibit`, `mbit`, `mibit`, `gbit`, `gibit` | `Memory.kilobits(n)`, etc.                   |
| Large sizes | `tb`, `tib`, `pb`, `pib`                          | `Memory.terabytes(n)`, `Memory.tebibytes(n)` |

**Rationale**: Bit-based units are rarely used in code (more common in network specs), and terabyte/petabyte sizes are
uncommon enough to warrant explicit constructors.

## See Also

- [RazorForge Memory Model](RazorForge-Memory-Model.md) - Memory management
- [RazorForge Numeric Types](RazorForge-Numeric-Types.md) - Numeric types
- [Suflae Memory Size Literals](Suflae-Memory-Size-Literals.md) - Suflae version
