# Text and I/O

## Text Types in RazorForge

RazorForge has four text types:

### Text (UTF-8, O(n) random access)
```razorforge
let message: Text = ''Hello, World!''
let unicode = ''Unicode: \u2764\U0001F600''  # 4-byte and 8-byte Unicode
let formatted = f''Sum is {2 + 2}''          # Format string with f prefix
```

### Text8 (List<u8>)
```razorforge
let raw: Text8 = t8''Raw bytes''
let binary = Text8([72, 101, 108, 108, 111])
```

### Text16 (List<u16>)
```razorforge
let utf16: Text16 = t16''UTF-16 text''
```

### Text32 (List<u32>)
```razorforge
let utf32: Text32 = t32''UTF-32 text''
```

### Letter (u32 codepoint)
```razorforge
let letter: Letter = 'A'
let unicode_letter: Letter = '\u2764'

# Letter operations
let next = letter.skip(1)      # Skip forward
let prev = letter.rewind(1)    # Go back
let code = letter.to_codepoint()
let from_code = Letter.from_codepoint!(0x41)
```

### Bytes (List<u8> with hex display)
```razorforge
let data: Bytes = b''\x48\x65\x6C\x6C\x6F''  # Hello in hex
let mixed = b''Text\x00\xFF''  # Mix text and hex
```

## Text in Cake

Cake uses Text with T8, T16, T32 juggling for encoding:
```cake
let message = ''Hello, World!''
let name = ''Alice''
let greeting = f''Hello, {name}!''  # Format string with f prefix

# Text literals
let normal = ''Line 1\nLine 2''    # With escapes
let raw = r''C:\path\to\file''     # Raw string
let formatted = f''2 + 2 = {2+2}''  # Format string

# Internal encoding handling
# Cake automatically juggles between T8, T16, T32 as needed
```

## String/Text Literals

Both languages use single quotes for strings:
- Regular strings: `''text''`
- Raw strings: `r''raw''`
- Format strings: `f''formatted {expr}''` (f prefix required)
- Unicode escapes: `\uXXXX` (4-byte), `\UXXXXXXXX` (8-byte)

RazorForge specific:
- Text8: `t8''text''`
- Text16: `t16''text''`
- Text32: `t32''text''`
- Bytes: `b''\x48\x65''`
- Letter: `'A'` (single character)

## I/O Operations

### Cake I/O
```cake
import io/{write, read_line}
import fs/{read_file, write_file}

recipe main():
    # Console I/O
    write(''Enter your name:'')
    let name = read_line()
    
    # File I/O
    let content = read_file(''input.txt'')
    unless content:
        write(''Failed to read file'')
        return
    
    write_file(''output.txt'', content.upper())
```

### RazorForge I/O
```razorforge
import io/{write, read_line}
import fs/{read_file!, write_file!}

func main() {
    # Console I/O
    write(''Enter your name:'')
    let name = read_line()
    
    # File I/O with ! (can crash)
    let content = read_file!(''input.txt'')
    write_file!(''output.txt'', content.to_upper())
}
```