# Raw Binary Data in Suflae

## Core Types

| Type          | Description               |
|:--------------|:--------------------------|
| `Byte`        | 8-bit raw byte (no text)  |
| `Bytes`       | Immutable raw binary data |
| `BytesBuffer` | Mutable raw binary buffer |

**Important**: These types hold **raw binary data**, not text. There is no encoding assumption.

**For Unicode text**, see [Suflae-Text](Suflae-Text.md).

---

## Byte Type

`Byte` is an 8-bit raw value, the fundamental unit of binary data.

**Important**: A `Byte` is a raw 8-bit value with **no encoding assumption**. It is not a UTF-8 code unit or a
character.

```suflae
let zero: Byte = b'\x00'     # Null byte
let max: Byte = b'\xFF'      # Value 255
let ascii_a: Byte = b'A'     # Value 65 (happens to be ASCII 'A')
```

### Byte Operations

```suflae
let b: Byte = b'\x41'

# Access raw value
let val: U8 = b.value        # 65

# Range check
let is_printable = b.in_range(low: 0x20, high: 0x7E)

# Parsing helpers (useful for binary protocols)
let is_hex = b.is_hex_digit()
let hex_val = b.hex_value!()  # Crashes if not hex digit

let is_digit = b.is_digit()   # ASCII 0-9
let digit_val = b.digit_value!()
```

### Minimal Byte API

The `Byte` type has a minimal API since it represents raw data, not text:

```suflae
record Byte:
    value: U8  # The raw 8-bit value

# Comparison
routine Byte.__eq__(other: Byte) -> Bool
routine Byte.__cmp__(other: Byte) -> ComparisonSign

# Range check
routine Byte.in_range(low: U8, high: U8) -> Bool

# Parsing helpers
routine Byte.is_ascii() -> Bool       # value <= 0x7F
routine Byte.is_digit() -> Bool       # ASCII 0-9
routine Byte.digit_value!() -> S8     # 0-9 or crash
routine Byte.is_hex_digit() -> Bool   # 0-9, A-F, a-f
routine Byte.hex_value!() -> S8       # 0-15 or crash
```

---

## Bytes (Immutable)

**Bytes** is an immutable raw binary data type.

```suflae
let data: Bytes = b"Hello"              # Raw bytes (ASCII values)
let binary: Bytes = b"\x00\x01\x02\x03" # Arbitrary binary data
let png_header: Bytes = b"\x89PNG\r\n\x1A\n"

# Indexing
let first: Byte = data[0]    # Get first byte (__getitem__!)

# Subsequence - use slice method
let sub = data.slice(from: 1, to: 4).Bytes()  # Bytes from index 1 to 3

# Length
let len = data.count()
```

**Methods**:

| Method              | Parameters      | Returns       | Description                                         |
|---------------------|-----------------|---------------|-----------------------------------------------------|
| `[index]`           | `index: UAddr`  | `Byte`        | Get byte (`__getitem__!`, crashes if out of bounds) |
| `try_getitem`       | `index: UAddr`  | `Byte?`       | Safe get                                            |
| `count`             | —               | `UAddr`       | Number of bytes                                     |
| `is_empty`          | —               | `Bool`        | Check if empty                                      |
| `starts_with`       | `prefix: Bytes` | `Bool`        | Check if starts with prefix                         |
| `ends_with`         | `suffix: Bytes` | `Bool`        | Check if ends with suffix                           |
| `decode_utf8`       | —               | `Text!`       | Decode as UTF-8 (can fail)                          |
| `decode_utf8_lossy` | —               | `Text`        | Decode UTF-8, replace invalid with U+FFFD           |
| `BytesBuffer`       | —               | `BytesBuffer` | Convert to mutable buffer                           |

**Use Cases:**

- Binary file I/O (images, executables, etc.)
- Network protocols
- Interfacing with C libraries
- Cryptographic data
- Any raw byte data

**Characteristics:**

- **Raw binary**: No encoding assumption
- **Immutable**: Cannot be modified after creation
- **Dynamic capacity**: Size determined at creation
- **Entity semantics**: Shared references

---

## BytesBuffer (Mutable)

**BytesBuffer** is a mutable raw binary buffer.

```suflae
let buffer: BytesBuffer = BytesBuffer()

buffer.add_all(b"\x89PNG")
buffer.add_last(b'\r')
buffer.add_last(b'\n')
buffer.add_all(b"\x1A\n")

buffer[0] = b'\x00'  # Modify in place (__setitem__!)

# Convert to immutable
let data: Bytes = buffer.Bytes()
```

**Methods**:

| Method             | Parameters                 | Returns | Description                                         |
|--------------------|----------------------------|---------|-----------------------------------------------------|
| `add_last`         | `byte: Byte`               | —       | Append byte                                         |
| `add_first`        | `byte: Byte`               | —       | Prepend byte                                        |
| `add`              | `at: UAddr, byte: Byte`    | —       | Insert at position                                  |
| `add_all`          | `bytes: Bytes`             | —       | Append multiple                                     |
| `add_all`          | `at: UAddr, bytes: Bytes`  | —       | Insert multiple at position                         |
| `remove_last!`     | —                          | `Byte`  | Remove from end (crashes if empty)                  |
| `remove_first!`    | —                          | `Byte`  | Remove from start (crashes if empty)                |
| `remove!`          | `at: UAddr`                | `Byte`  | Remove at position (crashes if out of bounds)       |
| `try_remove_last`  | —                          | `Byte?` | Safe remove from end                                |
| `try_remove_first` | —                          | `Byte?` | Safe remove from start                              |
| `try_remove`       | `at: UAddr`                | `Byte?` | Safe remove at position                             |
| `[index]`          | `index: UAddr`             | `Byte`  | Get byte (`__getitem__!`, crashes if out of bounds) |
| `[index] = byte`   | `index: UAddr, byte: Byte` | —       | Set byte (`__setitem__!`, crashes if out of bounds) |
| `try_getitem`      | `index: UAddr`             | `Byte?` | Safe get                                            |
| `try_setitem`      | `index: UAddr, byte: Byte` | `Bool?` | Safe set                                            |
| `count`            | —                          | `UAddr` | Number of bytes                                     |
| `is_empty`         | —                          | `Bool`  | Check if empty                                      |
| `clear`            | —                          | —       | Remove all bytes                                    |
| `Bytes`            | —                          | `Bytes` | Convert to immutable                                |

**Use Cases:**

- Building binary data incrementally
- Packet construction
- Buffer manipulation
- Binary protocol encoding

---

## Bytes Literals

```suflae
# Bytes literals (raw binary)
let data: Bytes = b"Hello"           # Raw bytes (ASCII values 72, 101, 108, 108, 111)
let binary: Bytes = b"\x00\xFF\xFE"  # Arbitrary binary data

# Raw bytes (no escapes)
let raw: Bytes = br"C:\Users\path"

# Format bytes (interpolation)
let formatted: Bytes = bf"Value: {x}"

# Byte literal
let b: Byte = b'A'    # 8-bit raw byte (value 65)
let null_byte: Byte = b'\x00'
```

## Escape Sequences

### Common Escapes

| Escape | Meaning                |
|--------|------------------------|
| `\\`   | Backslash              |
| `\'`   | Single quote           |
| `\"`   | Double quote           |
| `\n`   | Newline (0x0A)         |
| `\r`   | Carriage return (0x0D) |
| `\t`   | Tab (0x09)             |
| `\0`   | Null (0x00)            |

### Hex Escape

```suflae
# \xFF - hex byte escape (exactly 2 hex digits)
let byte: Byte = b'\xFF'
let bytes: Bytes = b"Hello\x00World"  # Embedded null byte
let binary: Bytes = b"\x89\x50\x4E\x47"  # PNG magic bytes
```

---

## Common Operations

### Bytes Operations (Immutable)

```suflae
let data: Bytes = b"\x89PNG\r\n\x1A\n"

# Indexing (read-only)
let first = data[0]  # Get first Byte (__getitem__!)
# data[0] = b'\x00'  # ERROR: Bytes is immutable

# Length
let len = data.count()

# Subsequence - use slice method
let magic = data.slice(from: 0, to: 4).Bytes()  # First 4 bytes

# Concatenation (creates new Bytes)
let extended = data + b"\x00\x00"

# Iteration
for byte in data:
    process(byte)

# Check prefix/suffix
let is_png = data.starts_with(b"\x89PNG")
let has_trailer = data.ends_with(b"\x00")
```

### BytesBuffer Operations (Mutable)

```suflae
let buffer: BytesBuffer = BytesBuffer()

# Adding bytes
buffer.add_last(b'\x89')       # Add single byte at end
buffer.add_all(b"PNG")         # Add multiple bytes at end
buffer.add_first(b'\x00')      # Add single byte at start
buffer.add(at: 5, b'\r')       # Insert at position

# Indexing and modification
buffer[0] = b'\x00'            # Modify in place (__setitem__!)
let first = buffer[0]          # Get first byte (__getitem__!)

# Removing (crash if empty/out of bounds)
let last = buffer.remove_last!()
let removed = buffer.remove!(at: 3)

# Safe variants
let maybe = buffer.try_remove_last()

# Length
let len = buffer.count()

# Clear
buffer.clear()

# Iteration
for byte in buffer:
    process(byte)
```

### Conversion to Text

```suflae
# Bytes to Text (explicit UTF-8 decoding)
let data: Bytes = b"Hello, World!"

# Decode as UTF-8 (can fail if invalid)
let text = data.decode_utf8()           # Bytes -> Text or error

# Decode with replacement (never fails)
let text_lossy = data.decode_utf8_lossy()  # Replace invalid with U+FFFD

# Text to Bytes (UTF-8 encoding)
let text: Text = "Hello"
let bytes = text.encode_utf8()          # Text -> Bytes
```

---

## Reading/Writing Files

```suflae
# Read binary file
let data: Bytes = read_file_bytes("image.png")

# Write binary file
let png_header: Bytes = b"\x89PNG\r\n\x1A\n"
write_file("output.bin", png_header)

# Append to binary file
append_file("log.bin", b"\x00\x01\x02")
```

---

## Use Cases

### Binary File Headers

```suflae
let data: Bytes = read_file_bytes("unknown_file")

# Check file type by magic number
when true:
    data.starts_with(b"\x89PNG") => show("PNG image")
    data.starts_with(b"\xFF\xD8\xFF") => show("JPEG image")
    data.starts_with(b"PK\x03\x04") => show("ZIP archive")
    data.starts_with(b"\x7FELF") => show("ELF executable")
    data.starts_with(b"MZ") => show("DOS/Windows executable")
    _ => show("Unknown format")
```

### Network Protocols

```suflae
routine build_packet(payload: Bytes) -> Bytes:
    let buffer: BytesBuffer = BytesBuffer()

    # Header
    buffer.add_all(b"\x01\x00")            # Version
    buffer.add_last(Byte(payload.count())) # Length (simplified)

    # Payload
    buffer.add_all(payload)

    # Checksum
    let checksum = calculate_checksum(buffer.Bytes())
    buffer.add_last(checksum)

    return buffer.Bytes()
```

### Hex Encoding

```suflae
routine bytes_to_hex(data: Bytes) -> Text:
    let buffer: TextBuffer = TextBuffer()
    for byte in data:
        let high = byte.value >> 4
        let low = byte.value & 0x0F
        buffer.add_last(hex_char(high))
        buffer.add_last(hex_char(low))
    return buffer.Text()

# Usage
let data: Bytes = b"\x89PNG"
let hex = bytes_to_hex(data)  # "89504E47"
```

---

## Performance Considerations

| Type          | Memory per element | Indexing |
|---------------|--------------------|----------|
| `Bytes`       | 1 byte             | O(1)     |
| `BytesBuffer` | 1 byte             | O(1)     |

**Recommendation:**

- Use `Bytes`/`BytesBuffer` for all binary data
- Use `Text`/`TextBuffer` for Unicode text (see [Suflae-Text](Suflae-Text.md))
- Convert explicitly with `.decode_utf8()` / `.encode_utf8()`

---

## Type Summary

| Type          | Mutable | Use Case                  |
|---------------|---------|---------------------------|
| `Bytes`       | No      | Immutable binary data     |
| `BytesBuffer` | Yes     | Building/modifying binary |

**Element Type:**

| Type   | Size  | Purpose                |
|--------|-------|------------------------|
| `Byte` | 8-bit | Raw byte (no encoding) |

---

**For Unicode text**, see [Suflae-Text](Suflae-Text.md).

**Note**: Suflae does not have fixed-size bytes types (`FixedBytes<N>`, `ValueBytes<N>`, etc.). For those, use
RazorForge.
