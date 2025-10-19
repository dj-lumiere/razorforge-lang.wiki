# Hello World Examples

## Cake Version

```cake
# hello.cake
show("Hello from Cake! 🍰")
```

### Running:

```bash
cake hello.cake
```

## RazorForge Version

```razorforge
# hello.rf
import Console/{show}

recipe main() {
    show("Hello from RazorForge! ⚔️")
}
```

### Running:

```bash
razorforge build hello.rf
./hello
```

## Interactive Versions

### Cake—With User Input

```cake
import Console/{show, input_line}

recipe main():
    show("What's your name?")
    let name = input_line()
    
    unless name:
        show("No name provided!")
        return
    
    show(f"Hello, {name}! Welcome to Cake!")
```

### RazorForge—With Error Handling

```razorforge
import Console/{show, input_line}

recipe main() {
    show("What's your name?")
    
    # Unhappy path first
    whem check_input_line() {
        is Error e => show(f"Error reading input: {e}"),
        name => show(f"Hello, {name}! Welcome to RazorForge!")
    }
}
```
