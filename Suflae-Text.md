# Text Handling in Suflae

Suflae provides convenient text type aliases that simplify the generic text system from RazorForge. Most Suflae code
uses these simplified types instead of explicit generic parameters.

## Core Types

| Suflae Type  | RazorForge Equivalent  | Description                            |
|:-------------|:-----------------------|:---------------------------------------|
| `letter`     | `letter32`             | 32-bit character (UTF-32 default)      |
| `byte`       | `letter8`              | 8-bit character (UTF-8 default)        |
| `Text`       | `Text<letter32>`       | Immutable 32-bit text (UTF-32 default) |
| `TextBuffer` | `TextBuffer<letter32>` | Mutable 32-bit text buffer             |
| `Bytes`      | `Text<letter8>`        | Immutable 8-bit text (UTF-8 default)   |
| `ByteBuffer` | `TextBuffer<letter8>`  | Mutable 8-bit text buffer              |

**Note**: For explicit control over character encodings (8-bit, 16-bit, 32-bit) or other advanced features,
use [RazorForge-Text](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Text).

## Character Types

Suflae provides two simplified character types:

- `letter`—32-bit character (UTF-32 default). This is the default character type in Suflae.
- `byte`—8-bit character (UTF-8 default). Use for memory-efficient text or binary data.

**Important**: A `letter` represents a single Unicode **codepoint**, not a grapheme cluster. This means a single visible
character (like an emoji with skin tone modifier) may be composed of multiple `letter` values.

```suflae
# letter (32-bit) - default character type
let a: letter = 'A'      # Latin letter
let emoji: letter = '😀'  # Emoji (single codepoint)
let cjk: letter = '中'   # CJK character

# byte (8-bit) - for UTF-8 or binary data
let ascii: byte = b'A'
let space: byte = b' '
```

**Note**: For 16-bit characters or explicit control over encodings,
use [RazorForge-Text](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Text) with `letter16` or other
generic types.

## Text (Immutable)

**Text** is an immutable string type using 32-bit characters (UTF-32 default).

```suflae
# Using Suflae's convenient alias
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

**Use Cases:**

- Immutable strings that won't change
- String literals and constants
- Functional-style text processing
- When you need to share text without mutation concerns

**Characteristics:**

- **32-bit characters**: UTF-32 default encoding
- **Immutable**: Cannot be modified after creation
- **Dynamic capacity**: Size determined at creation
- **Entity semantics**: Shared references

## TextBuffer (Mutable)

**TextBuffer** is a mutable text buffer using 32-bit characters (UTF-32 default).

```suflae
# Using Suflae's convenient alias
let buffer: TextBuffer = TextBuffer()

# All standard mutable operations work
buffer.append('H')
buffer.extend("ello, World!")
buffer[0] = 'h'  # OK: TextBuffer is mutable

# Building text incrementally
buffer.extend("Hello, ")
buffer.extend("世界!")
```

**Use Cases:**

- Building strings incrementally
- String manipulation and processing
- When you need mutable text operations
- Text parsing and tokenization

**Characteristics:**

- **32-bit characters**: UTF-32 default encoding
- **Mutable**: Can be modified
- **Dynamic capacity**: Grows as needed
- **Entity semantics**: Shared references

## Bytes (Immutable 8-bit)

**Bytes** is an immutable 8-bit text type (UTF-8 default), useful for:

- Working with UTF-8 encoded text
- Interfacing with web APIs
- Memory-constrained environments
- Binary data that happens to be text

```suflae
let utf8: Bytes = b"Hello"

# 8-bit operations
let first: byte = utf8[0]
let slice = utf8[0 to 5]
```

## ByteBuffer (Mutable 8-bit)

**ByteBuffer** is a mutable 8-bit text buffer (UTF-8 default).

```suflae
let buffer: ByteBuffer = ByteBuffer()
buffer.extend("Hello")
buffer.append(b' ')
buffer.extend("World")

# Mutable modification
buffer[0] = b'h'
```

## Text Literals

```suflae
# Text literals (32-bit UTF-32)
let text: Text = "Hello, world!"

# Bytes literals (8-bit UTF-8)
let bytes: Bytes = b"Hello, world!"

# Raw text (no escapes)
let raw: Text = r"C:\Users\path"
let raw_bytes: Bytes = br"C:\Users\path"

# Format text (interpolation)
let formatted: Text = f"Value: {x}"
let formatted_bytes: Bytes = bf"Value: {x}"

# Character literals
let ch: letter = 'A'        # 32-bit character
let ch_byte: byte = b'A'    # 8-bit character
```

## Common Operations

### Text Operations (Immutable)

```suflae
let text: Text = "Hello"

# Indexing (read-only)
let first = text[0]  # Get first letter
# text[0] = 'h'  # ERROR: Text is immutable

# Length
let len = text.length()

# Slicing (creates new Text)
let sub = text[1 to 4]  # "ell"

# Concatenation (creates new Text)
let result = text + ", World!"

# Iteration
for letter in text {
    process(letter)
}
```

### TextBuffer Operations (Mutable)

```suflae
let buffer: TextBuffer = TextBuffer()

# Appending
buffer.append('H')       # Add single letter
buffer.extend("ello!")   # Add multiple letters

# Indexing and modification
buffer[0] = 'h'          # Modify in place
let first = buffer[0]    # Get first letter

# Inserting
buffer.insert(5, ',')    # Insert at position

# Length
let len = buffer.length()

# Iteration
for letter in buffer {
    process(letter)
}
```

### Conversion Between Types

```suflae
# Convert between Text and Bytes
let text: Text = "Hello"
let bytes = text.to_8bit()      # Bytes (UTF-8)
let back = bytes.to_32bit()     # Text (UTF-32)

# Convert between immutable and mutable
let immutable: Text = "Hello"
let mutable = immutable.to_buffer()  # TextBuffer
let back_to_text = mutable.to_text() # Text
```

### Letter Operations

```suflae
let ch: letter = 'A'

# Don't allow arithmetic (prevents bugs)
# ch + 1  # ERROR: Can't add to letters

# Use explicit navigation
let next = ch.skip(1)      # 'B'
let prev = ch.rewind(1)    # '@'

# Or work with codepoints
let code = ch.codepoint()           # 65u32
let new_letter = letter(code + 1)   # Explicit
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

# Building with ByteBuffer
let buffer: ByteBuffer = ByteBuffer()
buffer.extend(b"Hello")
buffer.append(b' ')
buffer.extend(b"World")

# Convert to Text for processing
let text = bytes.to_32bit()  # Text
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
| Memory per ASCII  | 1 byte          | 4 bytes         |
| Memory per CJK    | 3 bytes         | 4 bytes         |
| Indexing          | O(1)            | O(1)            |
| Modification      | N/A (immut.)    | N/A (immut.)    |
| Iteration         | O(n)            | O(n)            |
| Web compatibility | Native          | Convert         |

**TextBuffer** and **ByteBuffer** have the same performance characteristics but support O(1) modification operations.

## When to Use What

### Use Text (32-bit, UTF-32 default)

- Default choice for most text operations
- O(1) character indexing
- Simple mental model
- Direct codepoint representation

### Use Bytes (8-bit, UTF-8 default)

- Working with web APIs
- Memory is critically constrained
- Interfacing with UTF-8 systems
- Reading/writing UTF-8 files

### Use TextBuffer or ByteBuffer

- Building strings incrementally
- Need mutable text operations
- Text parsing and tokenization
- String manipulation

## Key Design: Immutable vs. Mutable

Suflae provides two complementary text patterns:

- **Text/Bytes**: Immutable, efficient for sharing
- **TextBuffer/ByteBuffer**: Mutable, efficient for building

This separation provides:

- **Clear intent**: Immutable by default
- **Performance**: Choose the right tool
- **Safety**: Immutable text can be safely shared
- **Simplicity**: No hidden copying or mutation

## Advanced Usage

For advanced text handling with explicit type parameters, fixed-size types, or resident types,
see [RazorForge-Text](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Text).

### When You Need RazorForge Features

Use RazorForge's generic text types when you need:

- Fixed-size text types (`ValueText<T, N>`, `FixedText<T, N>`, `FixedTextBuffer<T, N>`)
- Explicit control over character encoding
- 16-bit text (`Text<letter16>`, `TextBuffer<letter16>`)
- Resident types for embedded systems
- Value semantics with `ValueText<T, N>`

```suflae
# Suflae still supports full RazorForge syntax when needed
import razorforge

let fixed: razorforge.FixedText<letter32, 64> = FixedText("Hello")
let utf16: razorforge.Text<letter16> = "World"
let value: razorforge.ValueText<letter32, 32> = "Stack text"
```
