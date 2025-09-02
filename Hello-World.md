# Hello World Examples

## Cake Version

```cake
# hello.cake
recipe main():
    write(''Hello from Cake! 🍰'')
```

### Running:

```bash
cake hello.cake
```

## RazorForge Version

```razorforge
# hello.rf
import io/{write}

func main() {
    write(''Hello from RazorForge! ⚔️'')
}
```

### Running:

```bash
razorforge build hello.rf
./hello
```

## Interactive Versions

### Cake - With User Input

```cake
import io/{write, read_line}

recipe main():
    write(''What's your name?'')
    let name = read_line()
    
    unless name:
        write(''No name provided!'')
        return
    
    write(f''Hello, {name}! Welcome to Cake!'')
```

### RazorForge - With Error Handling

```razorforge
import io/{write, read_line}

func main() {
    write(''What's your name?'')
    
    # Unhappy path first
    match check_read_line() {
        is Error e => write(f''Error reading input: {e}''),
        name => write(f''Hello, {name}! Welcome to RazorForge!'')
    }
}
```