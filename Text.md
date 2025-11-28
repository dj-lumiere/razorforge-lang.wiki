# Text Handling

## Core Types

RazorForge provides several generic text types organized by memory model:

| Type                    | Memory Model       | Capacity        | Mutability | Availability |
|:------------------------|:-------------------|:----------------|:-----------|:-------------|
| `Text<T>`               | Entity (dynamic)   | Growable        | Immutable  | Both         |
| `TextBuffer<T>`         | Entity (dynamic)   | Growable        | Mutable    | Both         |
| `ValueText<T, N>`       | Record (value)     | Fixed `N` chars | Immutable  | Both         |
| `FixedText<T, N>`       | Resident (bounded) | Up to `N` chars | Immutable  | RazorForge   |
| `FixedTextBuffer<T, N>` | Resident (bounded) | Up to `N` chars | Mutable    | RazorForge   |

**Type Parameter `T`**: Can be `letter` (32-bit, UTF-32 default), `letter8` (8-bit, UTF-8 default), or `letter16` (
16-bit, UTF-16 default)

## Type Hierarchy

### Letter Types

A single character value. All text types are generic over these letter types:

- `letter32`—32-bit character (default encoding: UTF-32)
- `letter8`—8-bit character (default encoding: UTF-8, but supports other 8-bit encodings)
- `letter16`—16-bit character (default encoding: UTF-16, but supports other 16-bit encodings)

**Important**: A `letter32` represents a single Unicode **codepoint**, not a grapheme cluster. This means a single
visible
character (like an emoji with skin tone modifier or a base character with combining diacritics) may be composed of
multiple `letter32` values. Neither RazorForge nor Suflae support grapheme cluster separation.

Most code should use `letter32` for simplicity and O(1) indexing.

```razorforge
let a: letter = 'A'      # Latin letter (32-bit, UTF-32 default)
let emoji: letter = '😀'  # Emoji (single codepoint)
let cjk: letter = '中'   # CJK character

# Different character widths
let ascii: letter8 = l8'A'      # 8-bit (UTF-8 default, can be ASCII, Latin-1, etc.)
let bmp: letter16 = l16'中'     # 16-bit (UTF-16 default, can be UCS-2, etc.)
```

### Text Types

#### Entity Text<T> (Immutable)

**Text<T>** is a generic immutable string type where `T` can be any letter type (`letter`, `letter8`, or `letter16`).

```razorforge
# Generic syntax - explicit type parameter required
let message: Text<letter32> = "Hello, 世界!"   # 32-bit immutable text (UTF-32 default)
let utf8: Text<letter8> = "Hello"            # 8-bit immutable text (UTF-8 default)
let utf16: Text<letter16> = "World"          # 16-bit immutable text (UTF-16 default)

# Text is immutable - these operations create NEW text values
let updated = message + "!"         # Concatenation creates new Text<letter32>
let substring = message[0 to 5]     # Slicing creates new Text<letter32>
# message[0] = 'h'  # ERROR: Text is immutable

# Multiline support
let multiline: Text<letter32> = "This is
a multiline
text" # It supports multiline by default!
```

**Use Cases:**

- Immutable strings that won't change
- String literals and constants
- Functional-style text processing
- When you need to share text without mutation concerns

**Characteristics:**

- **Entity semantics**: Shared references (use `share()`, `copy!()`)
- **Dynamic capacity**: Size determined at creation
- **Immutable**: Cannot be modified after creation
- **Generic**: Works with any letter type (`letter`, `letter8`, `letter16`)

#### Entity TextBuffer<T> (Mutable)

**TextBuffer<T>** is a generic mutable text buffer where `T` can be any letter type (`letter`, `letter8`, or
`letter16`).

```razorforge
# Generic syntax - explicit type parameter required
let buffer: TextBuffer<letter32> = TextBuffer()     # 32-bit mutable buffer (UTF-32 default)
let buffer8: TextBuffer<letter8> = TextBuffer()   # 8-bit mutable buffer (UTF-8 default)
let buffer16: TextBuffer<letter16> = TextBuffer() # 16-bit mutable buffer (UTF-16 default)

# All standard mutable operations work
buffer.append('H')
buffer.extend("ello, World!")
buffer[0] = 'h'  # OK: TextBuffer is mutable

# Building text incrementally
buffer8.extend("Hello, ")
buffer8.extend("世界!")
buffer8[0] = l8'h'  # Modify in place
```

**Use Cases:**

- Building strings incrementally
- String manipulation and processing
- When you need mutable text operations
- Text parsing and tokenization
- Writing generic routines that work with any letter encoding

**Characteristics:**

- **Entity semantics**: Shared references (use `share()`, `copy!()`)
- **Dynamic capacity**: Grows as needed
- **Mutable**: Can be modified
- **Generic**: Works with any letter type

---

## Fixed-Size Text Types (RazorForge)

### ValueText<T, N> (Record Type—Immutable)

**ValueText<T, N>** is a generic fixed-size immutable text with **value semantics**. These are record types that get
copied when assigned.

```razorforge
# Generic syntax - explicit type parameters required
let name: ValueText<letter32, 32> = "Alice"      # 32-bit, 32 chars max (UTF-32 default)
let ascii: ValueText<letter8, 32> = "Hello"    # 8-bit, 32 chars max (UTF-8 default)
let utf16: ValueText<letter16, 32> = "World"   # 16-bit, 32 chars max (UTF-16 default)

# Value semantics - full copy on assignment
let copy = name   # Full copy, 32 characters * 32 bits
let copy8 = ascii # Full copy, 32 characters * 8 bits
```

**Use Cases:**

- Small immutable text in records
- Mathematical vectors with text labels
- Network packet headers with fixed-size fields
- Variant payloads requiring fixed size
- Stack-allocated strings

**Characteristics:**

- **Value semantics**: Copied by value on assignment
- **Fixed capacity**: `N` characters maximum
- **Immutable**: Cannot be modified after creation
- **Stack-allocated**: Lives in temporary space by default
- **Generic**: Works with any letter type

### FixedText<T, N> (Resident Type—Immutable)

**RazorForge-only**. Generic fixed-capacity immutable text with **resident semantics**. For mutable fixed-capacity text,
use `FixedTextBuffer<T, N>`.

```razorforge
# Generic syntax - explicit type parameters required
let message: FixedText<letter32, 64> = FixedText("Hello, World!")
show(message.length()) # 12
# message.extend("!")  # ERROR: FixedText is immutable
# Maximum 64 characters (32 bits per character, UTF-32 default)

let log: FixedText<letter8, 256> = FixedText("System started")
# Maximum 256 characters (8 bits per character, UTF-8 default)

let buffer: FixedText<letter16, 128> = FixedText("Text here")
# Maximum 128 characters (16 bits per character, UTF-16 default)
```

**Use Cases:**

- Immutable global configuration strings
- Fixed-size constant text in embedded systems
- Hardware driver constant strings
- Real-time systems with bounded memory

**Characteristics:**

- **Resident semantics**: Permanent, fixed-address objects
- **Bounded capacity**: Up to N characters
- **Immutable**: Cannot be modified after creation
- **Persistent space**: For globals; dynamic space for locals
- **No heap allocation**: Predictable memory usage

### FixedTextBuffer<T, N> (Resident Type—Mutable)

**RazorForge-only**. Generic fixed-capacity mutable text buffer with **resident semantics**.

```razorforge
# Generic syntax - explicit type parameters required
let message: FixedTextBuffer<letter32, 64> = FixedTextBuffer()
message.extend("Hello")
message.extend(", World!")
# Maximum 64 characters (32 bits per character, UTF-32 default)

let log: FixedTextBuffer<letter8, 256> = FixedTextBuffer()
log.extend("System started")
log.extend(" - OK")
# Maximum 256 characters (8 bits per character, UTF-8 default)

let buffer: FixedTextBuffer<letter16, 128> = FixedTextBuffer()
buffer.extend("Text here")
# Maximum 128 characters (16 bits per character, UTF-16 default)

# Mutable counterpart to FixedText<T, N>
# FixedTextBuffer<T, N> = mutable FixedText<T, N>
```

**Reference Semantics:**

```razorforge
let text1: FixedTextBuffer<letter32, 32> = FixedTextBuffer()
text1.extend("Hello")

let text2 = text1  # Both reference the same buffer!
text2.extend(" World")

show(text1)  # Prints: "Hello World" (shared mutation)
```

**Use Cases:**

- Mutable global logging buffers in embedded systems
- Fixed-size message queues
- Hardware driver text buffers
- Real-time systems with bounded memory
- Generic code that works with any letter encoding

**Characteristics:**

- **Resident semantics**: Permanent, fixed-address objects
- **Bounded capacity**: Can grow up to N characters
- **Mutable**: Can be modified
- **Persistent space**: For globals; dynamic space for locals
- **No heap allocation**: Predictable memory usage
- **Generic**: Works with any letter type

**See [Collections](https://github.com/dj-lumiere/razorforge-lang/wiki/Collections)** for more details on resident types
and [RazorForge Resident](https://github.com/dj-lumiere/razorforge-lang/wiki/RazorForge-Resident) for the resident
memory model.

---

## Text Literals

```razorforge
# Text literals require explicit type annotation
let text: Text<letter32> = "Hello, world!"      # Text<letter32> (32-bit, UTF-32 default)
let utf8: Text<letter8> = "ASCII only"        # Text<letter8> (8-bit, UTF-8 default)
let utf16: Text<letter16> = "한글"            # Text<letter16> (16-bit, UTF-16 default)

# Raw text (no escapes)
let raw: Text<letter32> = r"C:\Users\path"

# Format text (interpolation)
let formatted: Text<letter32> = f"Value: {x}"

# Character literals
let ch: letter = 'A'                    # Single character (32-bit, UTF-32 default)
let ch8: letter8 = l8'A'                # 8-bit character (UTF-8 default, but can be any 8-bit encoding)
let ch16: letter16 = l16'中'            # 16-bit character (UTF-16 default, but can be any 16-bit encoding)

# Unicode escapes
let unicode8: letter8 = l8'\uFF'        # Unicode escape (\uXX for 8-bit)
let unicode16: letter16 = l16'\u1234'   # Unicode escape (\uXXXX for 16-bit)
let unicode32: letter = '\u12345678'    # Unicode escape (\uXXXXXXXX for 32-bit)
```

## Common Operations

### Text<T> Operations (Immutable)

```razorforge
let text: Text<letter32> = "Hello"

# Indexing (read-only)
let first = text[0]  # Get first letter
# text[0] = 'h'  # ERROR: Text is immutable

# Length
let len = text.length()

# Slicing (creates new Text)
let sub = text[1 to 4]  # "ell" (creates new Text<letter32>)

# Concatenation (creates new Text)
let result = text + ", World!"  # Creates new Text<letter32>

# Iteration
for letter in text {
    process(letter)
}
```

### TextBuffer<T> Operations (Mutable)

```razorforge
let buffer: Text<letter32> = TextBuffer()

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

# Slicing (creates new TextBuffer)
let sub = buffer[1 to 4]   # "ell" (creates new Text<letter32>)

# Iteration
for letter in buffer {
    process(letter)
}
```

### Conversion Between Types

```razorforge
# Convert between character widths (creates new Text)
let text32: Text<letter32> = "Hello"
let text16 = text32.to_16bit()      # Text<letter16>
let text8 = text32.to_8bit()        # Text<letter8>

# Explicit encoding (letter8/letter16 default to UTF-8/UTF-16, but support others)
let utf8_text: Text<letter8> = "Hello"                    # UTF-8 by default
let legacy = utf8_text.encode(encoding: CP949)            # Re-encode to CP949
let shift_jis = utf8_text.encode(encoding: SHIFT_JIS)     # Re-encode to Shift-JIS

# Convert between Text and TextBuffer
let immutable: Text<letter32> = "Hello"
let mutable = immutable.to_buffer()  # Text<letter32>
let back = mutable.to_text()         # Text<letter32>
```

### Letter Operations

```razorforge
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

### Text Building and Manipulation

```razorforge
# Building mutable text with TextBuffer
var buffer: TextBuffer<letter8> = TextBuffer()
buffer.extend(t8"Hello")    # Append all letters from "Hello"
buffer.append(l8' ')
buffer.extend(t8"World")

# In-place modification (only with TextBuffer)
buffer[6] = l8'U'  # Changes "World" to "Uorld"

# Immutable text concatenation
let name: Text<letter32> = "Alice"
let age_str: Text<letter32> = "30"
let message = f"User {name} is {age_str} years old"  # Creates Text<letter32>

# Concatenation (creates new Text)
let result: Text<letter32> = "Hello" + " " + "World"  # Creates new Text<letter32>
```

### Writing Files

```razorforge
# Write Text<T> to file
let text: Text<letter8> = "Hello, World!"
write_file("output.txt", text)  # Writes UTF-8

# Explicit encoding for legacy systems
let legacy = text.encode(CP949)
write_file("legacy.txt", legacy)

# Write TextBuffer to file
let buffer: TextBuffer<letter8> = TextBuffer()
buffer.extend("Hello, World!")
write_file("output.txt", buffer.to_text())
```

## Internationalization Readiness

### What's Supported

- ✅ **Full Unicode Support**: All text types handle Unicode codepoints correctly
- ✅ **Encoding Flexibility**: Can work with legacy encodings when needed
- ✅ **Memory Efficient**: UTF-8 by default (same as web standards)
- ✅ **Explicit Operations**: No hidden encoding conversions
- ✅ **Mutable by Default**: Text can be modified in-place like any list

### What's Not Built-In

- ❌ **Locale-Specific Formatting**: Number/date formatting per culture
- ❌ **Collation**: Culture-aware sorting
- ❌ **Text Shaping**: Complex script rendering (Arabic, Devanagari)
- ❌ **Normalization**: Unicode normalization forms (NFC, NFD)
- ❌ **Grapheme Cluster Separation**: Text indexing works at the codepoint level, not grapheme cluster level. A single
  `letter` represents a Unicode codepoint, which may not correspond to a user-perceived character (e.g., emoji with skin
  tone modifiers, combined diacritics)

### I18n Best Practices

```razorforge
# Store all user-facing text as UTF-8
let message: Text<letter8> = "Hello, 世界!"

# Use resource files for translations
import i18n/messages
let localized = messages.get("welcome", locale: "ja-JP")

# Don't assume character width
# 'A' is 1 column, '中' is 2 columns, '👨‍👩‍👧‍👦' is 1 grapheme cluster

# For display width, use proper libraries
import text/display
let width = display.width(text)  # Handles wide chars, combining marks
```

### Formatting for I18n

```razorforge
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

## Suflae Simplifications

Suflae provides convenient aliases for the most common text types:

| Suflae Alias | Equivalent To         | Description                            |
|:-------------|:----------------------|:---------------------------------------|
| `Bytes`      | `Text<letter8>`       | Immutable 8-bit text (UTF-8 default)   |
| `ByteBuffer` | `TextBuffer<letter8>` | Mutable 8-bit text buffer              |
| `Text`       | `Text<letter32>`      | Immutable 32-bit text (UTF-32 default) |
| `TextBuffer` | `Text<letter32>`      | Mutable 32-bit text buffer             |

```suflae
# Using Suflae's convenient aliases
let message: Text = "Hello, 世界!"         # Immutable 32-bit (UTF-32 default)
let utf8: Bytes = "Hello"                  # Immutable 8-bit (UTF-8 default)

# Mutable buffers
let buffer: TextBuffer = TextBuffer()      # Mutable 32-bit (UTF-32 default)
let byte_buffer: ByteBuffer = ByteBuffer() # Mutable 8-bit (UTF-8 default)

# TextBuffer operations
buffer.extend("Hello")
buffer.append('!')
buffer[0] = 'h'  # Mutable modification

# Text is immutable
let immutable: Text = "Hello"
# immutable[0] = 'h'  # ERROR: Text is immutable

# You can still use explicit generic syntax if needed
let explicit: Text<letter16> = "Text"      # 16-bit (UTF-16 default, less common in Suflae)
```

**Suflae simplifies text handling by:**

- Providing aliases for common cases (32-bit and 8-bit)
- Making 32-bit (UTF-32 default) the default with `Text`/`TextBuffer`
- Using `Bytes`/`ByteBuffer` for 8-bit (UTF-8 default) when needed
- Still allowing full generic syntax when needed
- Note: letter8/letter16 default to UTF-8/UTF-16 but support other encodings

## Performance Considerations

| Operation         | `Text<letter8>` | `Text<letter16>` | `Text<letter32>` |
|-------------------|-----------------|------------------|------------------|
| Memory per ASCII  | 1 byte          | 2 bytes          | 4 bytes          |
| Memory per CJK    | 3 bytes         | 2 bytes          | 4 bytes          |
| Indexing          | O(1)            | O(1)             | O(1)             |
| Modification      | N/A (immut.)    | N/A (immut.)     | N/A (immut.)     |
| Iteration         | O(n)            | O(n)             | O(n)             |
| Web compatibility | Native          | Convert          | Convert          |

**TextBuffer<T>** has the same performance characteristics but supports O(1) modification operations.

## Why 32-bit (UTF-32 default) is Recommended

`letter` (32-bit, UTF-32 default encoding) is recommended as the default for:

- O(1) character indexing
- No encoding errors in default UTF-32 mode
- Simplest mental model
- Direct codepoint representation

Use `letter8` (8-bit, UTF-8 default) or `letter16` (16-bit, UTF-16 default) when:

- Interfacing with system APIs (e.g., Windows uses UTF-16)
- Reading legacy files with specific encodings (CP949, Shift-JIS, etc.)
- Memory is critically constrained
- Working with web standards (UTF-8 is standard for web)
- Need compatibility with other encodings beyond UTF-8/UTF-16

## Key Design: Immutable Text vs. Mutable TextBuffer

RazorForge provides two complementary text types:

- **Text<T>**: Immutable, efficient for sharing and concatenation
- **TextBuffer<T>**: Mutable, efficient for building and modifying

This separation provides:

- **Clear intent**: Immutable by default, explicit when you need mutation
- **Performance**: Choose the right tool for the job
- **Safety**: Immutable text can be safely shared without cloning
- **Simplicity**: No hidden copying or mutation

All text types are generic over letter types (`letter`, `letter8`, `letter16`), providing flexibility without aliasing
complexity.
