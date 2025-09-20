# Text Handling

## Core Types

## Type Hierarchy

### Default Types (UTF-32)

- `letter` - 32-bit Unicode codepoint (default)
- `Text` - List<letter> (default)

### Compatibility Types

- `letter8`, `letter16` - For legacy encodings
- `Text8`, `Text16` - For system interfaces

Most code should use the default `letter` and `Text`.

### Letter Types

#### Letter

A single Unicode codepoint. The actual storage size varies by suffix:

- record **letter8**: 8-bit letter (ASCII/extended ASCII)
- record **letter16**: 16-bit letter (BMP characters)
- record **letter**: 32-bit letter (UTF-32 encoded)

```razorforge
let a: Letter = 'A'      # Latin letter
let emoji: Letter = '😀'  # Emoji (single codepoint)
let cjk: Letter = '中'   # CJK character

# Explicit sizing
let ascii: letter8 = l8'A'
let bmp: letter16 = l16'中'
```

### Text Types

#### Entity Text = List<letter>

**Text is simply a mutable list of letters.** No special string type—it's just a regular collection.

```razorforge
let message = "Hello, 世界!"  # Creates List<letter>
let multiline = "This is
a multiline
text" # It supports multiline by default!

# Text is mutable like any list
message[0] = 'h'  # Now "hello, 世界!"
message.append('!')  # Now "hello, 世界!!"
message.insert(5, ',')  # Insert at position
let indexed = "Hello"
indexed[2] = 'L'  # O(1) access and modification
```

#### Entity Text8 = List<letter8>

8-bit text, primarily UTF-8 but also supports legacy encodings.

```razorforge
let utf8 = t8"Hello, 世界!"        # List<letter8>
let ascii = t8"Hello"              # ASCII/Latin-1
# Since it's just a list, you can modify it
utf8[0] = l8'h'  # Now "hello, 世界!"
```

#### Entity Text16 = List<letter16>

16-bit text for Windows interop and Asian encodings.

```razorforge
let utf16 = t16"Hello"
utf16.append(l16'!')  # Append a 16-bit character
```

#### Record Chunk<N> = Array<letter, N>

Short, read-only fixed-width text that can be used as Dict keys and hashing.
If you don't specify the length, it defaults to 64.
```razorforge
let chunk = Chunk("Hello")  # Chunk<64> - default size
let chunk2: Chunk<128> = Chunk("Hello, World!")  # Explicit size

# Can be used as Dict keys since they're read only records:
let dict: Dict<Chunk, s32> = Dict()
dict[Chunk("key")] = 42
```

## Text Literals

```razorforge
# Text literals (creates List<Letter>)
let text = "Hello, world!"         # List<letter8> in RazorForge
let raw = r"C:\Users\path"         # Raw text (no escapes)
let formatted = f"Value: {x}"      # Text interpolation

# Specific encodings
let text8 = t8"ASCII only"        # List<letter8>, encoded to utf-8
let text16 = t16"한글"             # List<letter16>, encoded to utf-16
let Text = "😀🎉"            # List<letter>, encoded to utf-32

# Character literals
let letter = 'A'                    # Single character
let unicode = '\u00FF'              # Unicode escape (\uXX for 8-bit)
let unicode16 = '\u1234'            # Unicode escape (\uXXXX for 16-bit)
let unicode32 = '\u12345678'        # Unicode escape (\uXXXXXXXX for 32-bit)
let l8 = l8'A'
let l16 = l16'A'
```

## Common Operations

Since text is just `List<Letter>`, all list operations work:

### Basic List Operations

```razorforge
let text = "Hello"  # List<letter8>

# Indexing and modification
text[0] = l8'h'     # "hello"
let first = text[0] # Get first letter

# Length
let len = text.length()

# Appending
text.append(l8'!')  # "hello!"

# Inserting
text.insert(5, l8',')  # "hello,!"

# Slicing
let sub = text[1..4]  # "ell" (creates new list)

# Iteration (it's just a list!)
for letter in text {
    process(letter)
}
```

### Conversion Between Types

```razorforge
# Convert between encodings (creates new lists)
let utf8 = "Hello"         # List<letter8>
let utf16 = utf8.Text16()  # List<letter16>
let utf32 = utf8.Text()    # List<letter>

# Explicit encoding
let legacy = text.encode(encoding: CP949)
```

### Letter Operations

```razorforge
let letter: Letter = 'A'

# Don't allow arithmetic (prevents bugs)
# letter + 1  # ERROR: Can't add to letters

# Use explicit navigation
let next = letter.skip(1)      # 'B'
let prev = letter.rewind(1)    # '@'

# Or work with codepoints
let code = letter.codepoint()      # 65u32
let new_letter = Letter(code + 1)  # Explicit
```

### Text Building and Manipulation

Since text is just a list, building is straightforward:

```razorforge
# Building texts (just list operations)
var text = List<letter8>()
text.extend("Hello")    # Append all letters from "Hello"
text.append(l8' ')
text.extend("World")

# In-place modification
text[6] = l8'U'  # Changes "World" to "Uorld"
text[7..11] = "niverse"  # Changes "Uorld" to "Universe"

# Use f-texts for formatted building
let name = "Alice"
let age = 30
let message = f"User {name} is {age} years old"  # Creates List<Letter>

# Concatenation (list concatenation)
let result = "Hello" + " " + "World"  # List concatenation
```

### Writing Files

```razorforge
# Default: writes UTF-8
write_file("output.txt", text)

# Explicit encoding for legacy systems
write_file("legacy.txt", text.encode(CP949))

# For Cake: even simpler
write_file("output.txt", message)  # Always UTF-8
```

## Internationalization Readiness

### What's Supported

- ✅ **Full Unicode Support**: All text types handle Unicode correctly
- ✅ **Encoding Flexibility**: Can work with legacy encodings when needed
- ✅ **Proper Character Boundaries**: No breaking in middle of grapheme clusters
- ✅ **Memory Efficient**: UTF-8 by default (same as web standards)
- ✅ **Explicit Operations**: No hidden encoding conversions
- ✅ **Mutable by Default**: Text can be modified in-place like any list

### What's Not Built-In

- ❌ **Locale-Specific Formatting**: Number/date formatting per culture
- ❌ **Collation**: Culture-aware sorting
- ❌ **Text Shaping**: Complex script rendering (Arabic, Devanagari)
- ❌ **Normalization**: Unicode normalization forms (NFC, NFD)
- ❌ **Grapheme Clustering**: Single Letter may not be single visible character

### I18n Best Practices

```razorforge
# Store all user-facing text as UTF-8
let message = "Hello, 世界!"  # List<letter8>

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

## Cake Simplifications

In Cake, text handling is even simpler:

```cake
# Just use text - always List<letter>
let message = "Hello, 世界!"

# Automatic conversion from literals
let greeting = "Hello"  # Automatically List<letter>

# Since it's a list, all list operations work
message[0] = 'h'  # "hello, 世界!" (uses Letter which is 32-bit in Cake)
message.append('!')
```

## Performance Considerations

| Operation         | Text8   | Text16  | Text    |
|-------------------|---------|---------|---------|
| Memory per ASCII  | 1 byte  | 2 bytes | 4 bytes |
| Memory per CJK    | 3 bytes | 2 bytes | 4 bytes |
| Indexing          | O(1)    | O(1)    | O(1)    |
| Modification      | O(1)    | O(1)    | O(1)    |
| Iteration         | O(n)    | O(n)    | O(n)    |
| Web compatibility | Native  | Convert | Convert |

Since text is just a list, you get all the performance characteristics of the underlying list implementation.

## Text Literals

Both languages use double quotes for texts:

- Regular texts: `"text"`
- Raw texts: `r"raw"`
- Format texts: `f"formatted {expr}"` (f prefix required)

Both languages use single quotes for letters:

- Letter: `'A'` (single character)
- Unicode escapes:
    - 8-bit: `l8'\uXX'` (2 hex digits)
    - 16-bit: `l16'\uXXXX'` (4 hex digits)
    - 32-bit: `'\uXXXXXXXX'` (8 hex digits)

RazorForge specific:

- Text8: `t8"text"`
- Text16: `t16"text"`
- Text: `"text"`

## Why UTF-32 Default?

All languages default to UTF-32 (`text`/`letter`) for:
- O(1) character indexing
- No encoding errors
- Simplest mental model

Use `text8`/`text16` only when:
- Interfacing with system APIs
- Reading legacy files
- Memory is critically constrained

## Key Insight: Text = List<Letter>

The fundamental insight is that **text is not a special type**—it's just a regular list of letters. This means:

- All list operations work on text
- Text is mutable by default
- No special string manipulation APIs needed
- Concatenation is just list concatenation
- Slicing works like list slicing
- You can use all existing list algorithms on text

This design removes the complexity of having separate string and list types, making the language more consistent and
easier to learn.