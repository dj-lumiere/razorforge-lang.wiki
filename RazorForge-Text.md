# Text Handling in RazorForge

## Core Types

RazorForge provides text types organized by memory model:

| Type                  | Memory Model       | Capacity          | In-place mod. |
|:----------------------|:-------------------|:------------------|:--------------|
| `ValueText<N>`        | Record (value)     | Fixed `N` letters | Disallowed    |
| `ValueBytes<N>`       | Record (value)     | Fixed `N` bytes   | Disallowed    |
| `FixedText<N>`        | Resident (bounded) | Up to `N` letters | Disallowed    |
| `FixedTextBuffer<N>`  | Resident (bounded) | Up to `N` letters | Allowed       |
| `FixedBytes<N>`       | Resident (bounded) | Up to `N` bytes   | Disallowed    |
| `FixedBytesBuffer<N>` | Resident (bounded) | Up to `N` bytes   | Allowed       |
| `Text`                | Entity (dynamic)   | Growable          | Disallowed    |
| `TextBuffer`          | Entity (dynamic)   | Growable          | Allowed       |
| `Bytes`               | Entity (dynamic)   | Growable          | Disallowed    |
| `BytesBuffer`         | Entity (dynamic)   | Growable          | Allowed       |

## Character Types

Two character types for different use cases:

- `Letter` — 32-bit Unicode codepoint (UTF-32)
- `Byte` — 8-bit raw byte

**Important**: A `Letter` represents a single Unicode **codepoint**, not a grapheme cluster. This means a single
visible character (like an emoji with skin tone modifier or a base character with combining diacritics) may be composed
of multiple `Letter` values. RazorForge does not support grapheme cluster separation.

```razorforge
let a: Letter = 'A'        # Latin Letter (32-bit)
let emoji: Letter = '😀'   # Emoji (single codepoint)
let cjk: Letter = '中'     # CJK character

let ascii: Byte = b'A'     # 8-bit character
let space: Byte = b' '     # 8-bit space
```

---

## Entity Text Types (Dynamic)

### Text (Immutable, UTF-32)

**Text** is an immutable string type using 32-bit characters internally.

```razorforge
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

- **UTF-32 internally**: O(1) character indexing
- **Immutable**: Cannot be modified after creation
- **Dynamic capacity**: Size determined at creation
- **Entity semantics**: Shared references (use `share()`, `copy()`)

### TextBuffer (Mutable, UTF-32)

**TextBuffer** is a mutable text buffer using 32-bit characters.

```razorforge
let buffer: TextBuffer = TextBuffer()

buffer.append('H')
buffer.extend("ello, World!")
buffer[0] = 'h'  # OK: TextBuffer is mutable
```

**Use Cases:**

- Building strings incrementally
- String manipulation and processing
- When you need mutable text operations
- Text parsing and tokenization

### Bytes (Immutable, UTF-8)

**Bytes** is an immutable 8-bit text type (UTF-8), useful for:

- Working with UTF-8 encoded text
- Interfacing with web APIs
- Memory-constrained environments
- File I/O

```razorforge
let utf8: Bytes = b"Hello, 世界!"

let first: Byte = utf8[0]
let slice = utf8[0 to 5]
```

### BytesBuffer (Mutable, UTF-8)

**BytesBuffer** is a mutable 8-bit text buffer.

```razorforge
let buffer: BytesBuffer = BytesBuffer()
buffer.extend(b"Hello")
buffer.append(b' ')
buffer.extend(b"World")

buffer[0] = b'h'  # Modify in place
```

---

## Resident Text Types (Fixed-Size)

### FixedText<N> (Immutable, UTF-32)

Fixed-capacity immutable text with **resident semantics**.

```razorforge
let message: FixedText<64> = FixedText("Hello, World!")
show(message.count) # 13
# Maximum 64 characters
```

**Use Cases:**

- Immutable global configuration strings
- Fixed-size constant text in embedded systems
- Real-time systems with bounded memory

### FixedTextBuffer<N> (Mutable, UTF-32)

Fixed-capacity mutable text buffer with **resident semantics**.

```razorforge
let buffer: FixedTextBuffer<64> = FixedTextBuffer()
buffer.extend("Hello")
buffer.extend(", World!")
# Maximum 64 characters
```

### FixedBytes<N> / FixedBytesBuffer<N> (UTF-8)

Same as above but for 8-bit UTF-8 text:

```razorforge
let log: FixedBytes<256> = FixedBytes(b"System started")

let buffer: FixedBytesBuffer<256> = FixedBytesBuffer()
buffer.extend(b"Log entry: ")
buffer.extend(b"OK")
```

---

## Record Text Types (Value Semantics)

### ValueText<N> (Immutable, UTF-32)

Fixed-size immutable text with **value semantics** (copied on assignment).

```razorforge
let name: ValueText<32> = "Alice"

# Value semantics - full copy on assignment
let copy = name   # Full copy, 32 characters × 32 bits
```

**Use Cases:**

- Small immutable text in records
- Network packet headers with fixed-size fields
- Variant payloads requiring fixed size
- Stack-allocated strings

### ValueBytes<N> (Immutable, UTF-8)

Fixed-size immutable 8-bit text with **value semantics**.

```razorforge
let tag: ValueBytes<16> = b"STATUS_OK"

let copy = tag  # Full copy, 16 bytes
```

---

## Text Literals

```razorforge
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
let ch: Letter = 'A'       # 32-bit character
let ch_byte: Byte = b'A'   # 8-bit byte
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

```razorforge
# \xFF - hex byte escape (exactly 2 hex digits)
let byte: Byte = b'\xFF'
let bytes: Bytes = b"Hello\x00World"  # Embedded null byte
```

### Unicode Escape (for Letter/Text)

```razorforge
# \uXXXXXXXX - Unicode codepoint escape (exactly 8 hex digits)
let letter: Letter = '\u00000041'        # 'A'
let emoji: Letter = '\u0001F600'         # 😀
let poop: Letter = '\u0001F4A9'          # 💩

let text: Text = "Hello \u00004E16\u0000754C"  # "Hello 世界"
```

---

## Common Operations

### Text Operations (Immutable)

```razorforge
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
for letter in text {
    process(letter)
}
```

### TextBuffer Operations (Mutable)

```razorforge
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
let len = buffer.count

# Iteration
for letter in buffer {
    process(Letter)
}
```

### Conversion Between Types

```razorforge
# Convert between Text and Bytes
let text: Text = "Hello"
let bytes = text.to_bytes()      # Bytes (UTF-8)
let back = bytes.to_text()       # Text (UTF-32)

# Convert between immutable and mutable
let immutable: Text = "Hello"
let mutable = immutable.to_buffer()  # TextBuffer
let back_to_text = mutable.to_text() # Text

# UTF-16 conversion (for Windows FFI)
let utf16_data: List<U16> = text.to_utf16()

danger! {
    MessageBoxW(0, utf16_data.snatch(), ...)
}
```

### Letter Operations

```razorforge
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

---

## UTF-16 Handling

RazorForge does not have a first-class UTF-16 text type. UTF-16 is handled via conversion methods for Windows FFI:

```razorforge
let text: Text = "Hello Windows"

# Convert to U16 list for Windows API
let utf16: List<U16> = text.to_utf16()

danger! {
    # Pass to Windows API
    MessageBoxW(0, utf16.snatch(), caption.to_utf16().snatch(), 0)
}
```

**Rationale:**

- UTF-16 is a "worst of both worlds" encoding (variable width like UTF-8, but uses more memory)
- Most code doesn't need UTF-16 - only Windows FFI
- Conversion at boundaries keeps the type system simple

---

## Writing Files

```razorforge
# Write Text to file (converts to UTF-8)
let text: Text = "Hello, World!"
write_file("output.txt", text)

# Write Bytes directly
let bytes: Bytes = b"Hello, World!"
write_file("output.txt", bytes)

# Explicit encoding
write_file("output.txt", text, encoding: UTF8)   # Default
write_file("legacy.txt", text, encoding: CP949)  # Legacy encoding
```

---

## Internationalization

### What's Supported

- ✅ **Full Unicode Support**: All text types handle Unicode codepoints correctly
- ✅ **Encoding Flexibility**: Can convert to legacy encodings when needed
- ✅ **O(1) Indexing**: UTF-32 internal representation

### What's Not Built-In

- ❌ **Locale-Specific Formatting**: Number/date formatting per culture
- ❌ **Collation**: Culture-aware sorting
- ❌ **Text Shaping**: Complex script rendering (Arabic, Devanagari)
- ❌ **Normalization**: Unicode normalization forms (NFC, NFD)
- ❌ **Grapheme Cluster Separation**: Indexing works at codepoint level

### Best Practices

```razorforge
# Store all user-facing text as Text or Bytes
let message: Text = "Hello, 世界!"

# Use resource files for translations
import i18n/messages
let localized = messages.get("welcome", locale: "ja-JP")

# For display width, use proper libraries
import text/display
let width = display.width(text)  # Handles wide chars
```

---

## Performance Considerations

| Type          | Memory per ASCII | Memory per CJK | Indexing |
|---------------|------------------|----------------|----------|
| `Text`        | 4 bytes          | 4 bytes        | O(1)     |
| `Bytes`       | 1 Byte           | 3 bytes        | O(1)     |
| `TextBuffer`  | 4 bytes          | 4 bytes        | O(1)     |
| `BytesBuffer` | 1 Byte           | 3 bytes        | O(1)     |

**Recommendation:**

- Use `Text`/`TextBuffer` for general text processing (O(1) indexing, simple)
- Use `Bytes`/`BytesBuffer` for I/O, web, memory-constrained scenarios

---

## Type Summary

| Category     | Immutable                       | Mutable                                     | Encoding      |
|--------------|---------------------------------|---------------------------------------------|---------------|
| **Entity**   | `Text`, `Bytes`                 | `TextBuffer`, `BytesBuffer`                 | UTF-32, UTF-8 |
| **Resident** | `FixedText<N>`, `FixedBytes<N>` | `FixedTextBuffer<N>`, `FixedBytesBuffer<N>` | UTF-32, UTF-8 |
| **Record**   | `ValueText<N>`, `ValueBytes<N>` | —                                           | UTF-32, UTF-8 |

**Character Types:**

| Type     | Size   | Purpose           |
|----------|--------|-------------------|
| `Letter` | 32-bit | Unicode codepoint |
| `Byte`   | 8-bit  | Raw byte          |

---

**For Suflae text handling**, see [Suflae-Text](Suflae-Text.md) which uses the same simplified types.
