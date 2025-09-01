# Memory-Size-Literals.md

# Memory Size Literals

## Overview

Both RazorForge and Cake support memory size literals for expressing sizes in a human-readable way. These literals cover
both binary (base-2) and decimal (base-10) units.

## Basic Unit

The fundamental unit is the byte:

```razorforge
let size = 100b        # 100 bytes
let buffer = 256b      # 256 bytes
```

```cake
let size = 100b        # 100 bytes
let buffer = 256b      # 256 bytes
```

## Binary Units (IEC Standard)

Binary units use powers of 1024 (2^10). These are the standard units for memory and storage in computing.

### Bit Units

| Literal | Name    | Value                      | Example            |
|---------|---------|----------------------------|--------------------|
| `kibit` | Kibibit | 1,024 bits                 | `8kibit` = 1 KiB   |
| `mibit` | Mebibit | 1,048,576 bits             | `1mibit` = 128 KiB |
| `gibit` | Gibibit | 1,073,741,824 bits         | `1gibit` = 128 MiB |
| `tibit` | Tebibit | 1,099,511,627,776 bits     | `1tibit` = 128 GiB |
| `pibit` | Pebibit | 1,125,899,906,842,624 bits | `1pibit` = 128 TiB |

### Byte Units

| Literal | Name     | Value                       | Example  |
|---------|----------|-----------------------------|----------|
| `b`     | Byte     | 1 byte                      | `100b`   |
| `kib`   | Kibibyte | 1,024 bytes                 | `8kib`   |
| `mib`   | Mebibyte | 1,048,576 bytes             | `100mib` |
| `gib`   | Gibibyte | 1,073,741,824 bytes         | `2gib`   |
| `tib`   | Tebibyte | 1,099,511,627,776 bytes     | `1tib`   |
| `pib`   | Pebibyte | 1,125,899,906,842,624 bytes | `1pib`   |

## Decimal Units (SI Standard)

Decimal units use powers of 1000 (10^3). These are commonly used in networking and by storage manufacturers.

### Bit Units

| Literal | Name    | Value                      | Example             |
|---------|---------|----------------------------|---------------------|
| `kbit`  | Kilobit | 1,000 bits                 | `100kbit` = 12.5 KB |
| `mbit`  | Megabit | 1,000,000 bits             | `10mbit` = 1.25 MB  |
| `gbit`  | Gigabit | 1,000,000,000 bits         | `1gbit` = 125 MB    |
| `tbit`  | Terabit | 1,000,000,000,000 bits     | `1tbit` = 125 GB    |
| `pbit`  | Petabit | 1,000,000,000,000,000 bits | `1pbit` = 125 TB    |

### Byte Units

| Literal | Name     | Value                       | Example |
|---------|----------|-----------------------------|---------|
| `kb`    | Kilobyte | 1,000 bytes                 | `50kb`  |
| `mb`    | Megabyte | 1,000,000 bytes             | `100mb` |
| `gb`    | Gigabyte | 1,000,000,000 bytes         | `32gb`  |
| `tb`    | Terabyte | 1,000,000,000,000 bytes     | `4tb`   |
| `pb`    | Petabyte | 1,000,000,000,000,000 bytes | `1pb`   |

## Usage Examples

### Memory Allocation

```razorforge
# RazorForge
using get_heap(8kib) as buffer {          # 8,192 bytes
    # Use buffer
}  # Automatically freed

using get_stack(256b) as temp {           # 256 bytes on stack
    # Use temp
}

let large_buffer = get_heap(100mib)       # 104,857,600 bytes
let network_buffer = get_heap(64kb)       # 64,000 bytes (decimal)
```

```cake
# Cake (in bitter mode)
bitter recipe allocate_buffers():
    import razorforge_subsystem
    
    using get_heap(4kib) as cache {       # 4,096 bytes
        # Use cache
    }
    
    let video_buffer = get_heap(2gib)     # 2,147,483,648 bytes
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

# Network bandwidth calculation
let bandwidth = 100mbit                   # 100 megabits/second
let duration = 60s                        # 60 seconds
let total_data = bandwidth * duration     # 6,000 megabits = 750 MB
```

### Conditional Allocation

```razorforge
func allocate_appropriate(size: MemorySize) -> cptr<u8> {
    if size < 1kib {
        return get_stack(size)             # Small: use stack
    } else if size < 1mib {
        return get_heap(size)              # Medium: use heap
    } else {
        return get_large_pages(size)      # Large: use huge pages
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
let bytes_per_second = 10mbit / 8 / 1s    # 1.25 MB/s
```

## Common Conversions

```razorforge
# Convert between units
let kb_size = 1024b.to_kb()               # 1.024 kb (decimal)
let kib_size = 1024b.to_kib()             # 1 kib (binary)

let mb_in_bytes = 1mb.to_bytes()          # 1,000,000
let mib_in_bytes = 1mib.to_bytes()        # 1,048,576

# Bit to byte conversions
let bytes = 1kbit / 8                     # 125 bytes
let bits = 100b * 8                       # 800 bits
```

## Important Distinctions

### Binary vs Decimal

- **Binary (KiB, MiB, GiB)**: Used for RAM, cache, file systems
- **Decimal (KB, MB, GB)**: Used for network speeds, disk manufacturers

### Example of the Difference

```razorforge
let ram_size = 8gib           # 8,589,934,592 bytes (8 × 1024³)
let disk_size = 8gb           # 8,000,000,000 bytes (8 × 1000³)
let difference = ram_size - disk_size  # 589,934,592 bytes (~590 MB)
```

### Network vs Storage

```razorforge
# Network speeds use bits
let internet_speed = 100mbit  # 100 megabits per second
let download_rate = internet_speed / 8  # 12.5 MB/s

# Storage uses bytes  
let file_size = 700mb         # 700 megabytes
let download_time = file_size / download_rate  # 56 seconds
```

## Best Practices

1. **Use binary units (KiB, MiB, GiB) for**:
    - Memory allocation
    - Cache sizes
    - Buffer sizes
    - File system operations

2. **Use decimal units (KB, MB, GB) for**:
    - Network bandwidth
    - Data transfer rates
    - User-facing storage sizes

3. **Always use the appropriate unit**:
   ```razorforge
   # Good
   let cache = 64kib          # Clear it's binary
   let bandwidth = 10mbit     # Clear it's network
   
   # Confusing
   let cache = 65536b         # What unit system?
   let bandwidth = 1250000b   # Hard to read
   ```

4. **Be consistent within a module**:
   Don't mix binary and decimal units unless necessary for the domain.

## Platform Considerations

```razorforge
# Get platform-specific sizes
let page_size = runtime.compilerservice.page_size()      # Usually 4kib
let cache_line = runtime.compilerservice.cache_line()    # Usually 64b
let word_size = runtime.compilerservice.word_size()      # 4b or 8b

# Align allocations
let aligned_size = (size + page_size - 1) / page_size * page_size
```