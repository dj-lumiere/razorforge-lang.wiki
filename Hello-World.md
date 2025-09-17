# Hello World Examples

## Cake Version

```cake
# hello.cake
display("Hello from Cake! 🍰")
```

### Running:

```bash
cake hello.cake
```

## RazorForge Version

```razorforge
# hello.rf
import Console/{display}

recipe main() {
    display("Hello from RazorForge! ⚔️")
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
import Console/{display, input_line}

recipe main():
    display("What's your name?")
    let name = input_line()
    
    unless name:
        display("No name provided!")
        return
    
    display(f"Hello, {name}! Welcome to Cake!")
```

### RazorForge - With Error Handling

```razorforge
import Console/{display, input_line}

recipe main() {
    display("What's your name?")
    
    # Unhappy path first
    whem check_input_line() {
        is Error e => display(f"Error reading input: {e}"),
        name => display(f"Hello, {name}! Welcome to RazorForge!")
    }
}
```