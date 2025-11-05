# arttime - ASCII Art Clock

Display the current time in large, colorful ASCII art format in your terminal.

## Common Use Cases

- Display current time as ASCII art in the terminal
- Create a visually appealing clock for terminal sessions
- Monitor time with large, easy-to-read text
- Add fun/aesthetic elements to shell scripts or terminal sessions
- Display time with automatic color cycling

## Essential Flags

- `--help` - Display help message and available options
- `-c, --color` - Enable or set color mode for ASCII art display
- `-s, --size` - Adjust the size of the ASCII art text
- `-t, --time` - Display a specific time instead of current time
- `-f, --format` - Set time format (24-hour or 12-hour)
- `--no-seconds` - Hide seconds from the display
- `-l, --loop` - Continuously update display (live clock)
- `-d, --delay` - Set refresh interval in milliseconds (used with `--loop`)

## Practical Examples

```bash
# Display current time as ASCII art
arttime

# Display time with color enabled
arttime --color

# Run as a live clock updating every second
arttime --loop --delay 1000

# Display time in 12-hour format without seconds
arttime --format 12h --no-seconds

# Show help and available options
arttime --help

# Display a specific time in ASCII art
arttime --time 14:30:45

# Large ASCII art display with colors
arttime --size large --color --loop
```

## Important Notes

- The tool is primarily meant for display purposes and visual feedback
- The `--loop` flag creates a continuously updating display; use Ctrl+C to exit
- Color support depends on terminal capabilities
- Performance impact is minimal; safe to use in scripts and long-running sessions
- Some terminal emulators may render ASCII art differently depending on font selection

## Installation

If not already installed, arttime can be installed via:
```bash
# Using cargo (Rust package manager)
cargo install arttime

# Or check your system package manager
brew install arttime  # macOS
```
