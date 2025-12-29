# Text Handling in Suflae

Suflae uses the same simplified text types as RazorForge. For full documentation,
see [RazorForge-Text](RazorForge-Text.md).

## Core Types

| Suflae Type   | Description                  |
|:--------------|:-----------------------------|
| `Letter`      | 32-bit Unicode codepoint     |
| `Byte`        | 8-bit raw byte               |
| `Text`        | Immutable 32-bit text        |
| `TextBuffer`  | Mutable 32-bit text buffer   |
| `Bytes`       | Immutable raw bytes          |
| `BytesBuffer` | Mutable raw bytes buffer     |

## Character Types

Suflae provides two character types:

- `Letter` — 32-bit Unicode codepoint (UTF-32). This is the default character type.
- `Byte` — 8-bit raw byte. Use for binary data or byte-level operations.

**Important**: A `Letter` represents a single Unicode **codepoint**, not a grapheme cluster. This means a single visible
character (like an emoji with skin tone modifier) may be composed of multiple `Letter` values.

```suflae
# Letter (32-bit) - default character type
let a: Letter = 'A'      # Latin Letter
let emoji: Letter = '😀'  # Emoji (single codepoint)
let cjk: Letter = '中'   # CJK character

# Byte (8-bit) - for UTF-8 or binary data
let ascii: Byte = b'A'
let space: Byte = b' '
```

## Text (Immutable)

**Text** is an immutable string type using 32-bit characters (UTF-32).

```suflae
let message: Text = "Hello, 世界!"

# Text is immutable - these operations create NEW text values
let updated = message + "!"         # Concatenation creates new Text
let substring = message[0 to 5]     # Slicing creates new Text
# message[0] = 'h'  # ERROR: Text is immutable

# Multiline support
let multiline: Text = "This is
a multiline
text"
```

**Characteristics:**

- **32-bit characters**: UTF-32, O(1) indexing
- **Immutable**: Cannot be modified after creation
- **Dynamic capacity**: Size determined at creation
- **Entity semantics**: Shared references

## TextBuffer (Mutable)

**TextBuffer** is a mutable text buffer using 32-bit characters (UTF-32).

```suflae
let buffer: TextBuffer = TextBuffer()

buffer.append('H')
buffer.extend("ello, World!")
buffer[0] = 'h'  # OK: TextBuffer is mutable
```

**Characteristics:**

- **32-bit characters**: UTF-32, O(1) indexing
- **Mutable**: Can be modified
- **Dynamic capacity**: Grows as needed
- **Entity semantics**: Shared references

## Bytes (Immutable 8-bit)

**Bytes** is an immutable 8-bit text type (UTF-8), useful for:

- Working with UTF-8 encoded text
- Interfacing with web APIs
- Memory-constrained environments
- Binary data that happens to be text

```suflae
let utf8: Bytes = b"Hello"

let first: Byte = utf8[0]
let slice = utf8[0 to 5]
```

## BytesBuffer (Mutable 8-bit)

**BytesBuffer** is a mutable 8-bit text buffer (UTF-8).

```suflae
let buffer: BytesBuffer = BytesBuffer()
buffer.extend(b"Hello")
buffer.append(b' ')
buffer.extend(b"World")

buffer[0] = b'h'  # Mutable modification
```

## Text Literals

```suflae
# Text literals (32-bit UTF-32)
let text: Text = "Hello, world!"

# Bytes literals (8-bit raw bytes)
let bytes: Bytes = b"Hello, world!"

# Raw text (no escapes)
let raw: Text = r"C:\Users\path"
let raw_bytes: Bytes = br"C:\Users\path"

# Format text (interpolation)
let formatted: Text = f"Value: {x}"
let formatted_bytes: Bytes = bf"Value: {x}"

# Character literals
let ch: Letter = 'A'        # 32-bit character
let ch_byte: Byte = b'A'    # 8-bit byte
```

## Escape Sequences

### Common Escapes

| Escape | Meaning          |
|--------|------------------|
| `\\`   | Backslash        |
| `\'`   | Single quote     |
| `\"`   | Double quote     |
| `\n`   | Newline          |
| `\r`   | Carriage return  |
| `\t`   | Tab              |
| `\0`   | Null             |

### Byte Escape (for Byte/Bytes)

```suflae
# \xFF - hex byte escape (exactly 2 hex digits)
let byte: Byte = b'\xFF'
let bytes: Bytes = b"Hello\x00World"  # Embedded null byte
```

### Unicode Escape (for Letter/Text)

```suflae
# \uXXXXXXXX - Unicode codepoint escape (exactly 8 hex digits)
let letter: Letter = '\u00000041'        # 'A'
let emoji: Letter = '\u0001F600'         # 😀
let poop: Letter = '\u0001F4A9'          # 💩

let text: Text = "Hello \u00004E16\u0000754C"  # "Hello 世界"
```

## Common Operations

### Text Operations (Immutable)

```suflae
let text: Text = "Hello"

# Indexing (read-only)
let first = text[0]  # Get first Letter
# text[0] = 'h'  # ERROR: Text is immutable

# Length
let len = text.count

# Slicing (creates new Text)
let sub = text[1 to 4]  # "ell"

# Concatenation (creates new Text)
let result = text + ", World!"

# Iteration
for Letter in text:
    process(Letter)
```

### TextBuffer Operations (Mutable)

```suflae
let buffer: TextBuffer = TextBuffer()

# Appending
buffer.append('H')       # Add single Letter
buffer.extend("ello!")   # Add multiple letters

# Indexing and modification
buffer[0] = 'h'          # Modify in place
let first = buffer[0]    # Get first Letter

# Inserting
buffer.insert(5, ',')    # Insert at position

# Length
let len = buffer.count

# Iteration
for Letter in buffer:
    process(Letter)
```

### Conversion Between Types

```suflae
# Convert between Text and Bytes
let text: Text = "Hello"
let bytes = text.to_bytes()      # Bytes (UTF-8)
let back = bytes.to_text()       # Text (UTF-32)

# Convert between immutable and mutable
let immutable: Text = "Hello"
let mutable = immutable.to_buffer()  # TextBuffer
let back_to_text = mutable.to_text() # Text
```

### Letter Operations

```suflae
let ch: Letter = 'A'

# Don't allow arithmetic (prevents bugs)
# ch + 1  # ERROR: Can't add to letters

# Use explicit navigation
let next = ch.skip(1)      # 'B'
let prev = ch.rewind(1)    # '@'

# Or work with codepoints
let code = ch.codepoint()           # 65u32
let new_letter = Letter(code + 1)   # Explicit
```

### Text Building

```suflae
# Building mutable text with TextBuffer
let buffer: TextBuffer = TextBuffer()
buffer.extend("Hello")
buffer.append(' ')
buffer.extend("World")

# In-place modification (only with TextBuffer)
buffer[6] = 'U'  # Changes "World" to "Uorld"

# Immutable text concatenation
let name: Text = "Alice"
let age_str: Text = "30"
let message = f"User {name} is {age_str} years old"

# Concatenation (creates new Text)
let result: Text = "Hello" + " " + "World"
```

### Working with Bytes

```suflae
# UTF-8 text (memory efficient)
let bytes: Bytes = b"Hello, 世界!"

# Building with BytesBuffer
let buffer: BytesBuffer = BytesBuffer()
buffer.extend(b"Hello")
buffer.append(b' ')
buffer.extend(b"World")

# Convert to Text for processing
let text = bytes.to_text()  # Text
```

### Writing Files

```suflae
# Write Text to file
let text: Text = "Hello, World!"
write_file("output.txt", text)

# Write Bytes (UTF-8) to file
let bytes: Bytes = b"Hello, World!"
write_file("output.txt", bytes)

# Write TextBuffer to file
let buffer: TextBuffer = TextBuffer()
buffer.extend("Hello, World!")
write_file("output.txt", buffer.to_text())
```

## Internationalization

### Best Practices

```suflae
# Store all user-facing text as Text or Bytes
let message: Text = "Hello, 世界!"

# Use resource files for translations
import i18n/messages
let localized = messages.get("welcome", locale: "ja-JP")

# Don't assume character width
# 'A' is 1 column, '中' is 2 columns, '👨‍👩‍👧‍👦' is 1 grapheme cluster

# For display width, use proper libraries
import text/display
let width = display.width(text)
```

### Formatting for I18n

```suflae
# Don't hardcode formats
# Bad
let price = f"{amount} dollars"

# Good - use formatting library
import formatting/locale
let price = locale.format_currency(amount, "USD")

# Dates
let date_str = locale.format_date(date, style: Short)

# Numbers
let num_str = locale.format_number(1234.56)
# US: "1,234.56"
# DE: "1.234,56"
```

## Performance Considerations

| Operation         | `Bytes` (8-bit) | `Text` (32-bit) |
|-------------------|-----------------|-----------------|
| Memory per ASCII  | 1 Byte          | 4 bytes         |
| Memory per CJK    | 3 bytes         | 4 bytes         |
| Indexing          | O(1)            | O(1)            |
| Modification      | N/A (immut.)    | N/A (immut.)    |
| Iteration         | O(n)            | O(n)            |
| Web compatibility | Native          | Convert         |

**TextBuffer** and **BytesBuffer** have the same performance characteristics but support O(1) modification operations.

## When to Use What

### Use Text (32-bit, UTF-32)

- Default choice for most text operations
- O(1) character indexing
- Simple mental model
- Direct codepoint representation

### Use Bytes (8-bit, UTF-8)

- Working with web APIs
- Memory is critically constrained
- Interfacing with UTF-8 systems
- Reading/writing UTF-8 files

### Use TextBuffer or BytesBuffer

- Building strings incrementally
- Need mutable text operations
- Text parsing and tokenization
- String manipulation

## Key Design: Immutable vs. Mutable

Suflae provides two complementary text patterns:

- **Text/Bytes**: Immutable, efficient for sharing
- **TextBuffer/BytesBuffer**: Mutable, efficient for building

This separation provides:

- **Clear intent**: Immutable by default
- **Performance**: Choose the right tool
- **Safety**: Immutable text can be safely shared
- **Simplicity**: No hidden copying or mutation

## Type Summary

| Type          | Encoding | Mutable | Use Case                    |
|---------------|----------|---------|-----------------------------|
| `Text`        | UTF-32   | No      | Default text, O(1) indexing |
| `TextBuffer`  | UTF-32   | Yes     | Building/modifying text     |
| `Bytes`       | UTF-8    | No      | I/O, web, memory-efficient  |
| `BytesBuffer` | UTF-8    | Yes     | Building/modifying UTF-8    |

**Character Types:**

| Type     | Size   | Purpose           |
|----------|--------|-------------------|
| `Letter` | 32-bit | Unicode codepoint |
| `Byte`   | 8-bit  | Raw byte          |

---

**Note**: Suflae does not have fixed-size text types (`FixedText<N>`, `ValueText<N>`, etc.). For those, use RazorForge.
