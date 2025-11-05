# arttime

ASCII art timer and productivity tool with customizable visuals and timer functionality.

## Common Use Cases

- Display ASCII art with a timer overlay
- Set multiple timers with progress bars
- Customize visual appearance with colors and styles
- Feed keystrokes from external files for automation
- Display time in 12 or 24 hour format

## Essential Flags

`-a <name>` - Display a named a-art file from arttime's collection

`-b <name>` - Display a named b-art file from arttime's collection

`-t <str>` - Place text under the art display

`--random` - Select and display random art from arttime's collection

`-g <time[;time;...;[loop[N]]]>` - Set one or more timers with optional loop count

`--hours <12|24>` - Display times in 12 or 24 hour format (default varies by system)

`--ac <num>` - Set art color (value 0-15)

`--tc <num>` - Set title color (value 0-15)

`--theme <light|dark>` - Apply light or dark theme

`--style <0|1>` - Choose visual style (0 or 1)

`-k, --keypoem <name|file|fifo>` - Feed keystrokes from keypoem file or FIFO for automation

`--pa <str>` - Character or string for pending part of progress bar

`--pb <str>` - Character or string for complete part of progress bar

`--pl <num>` - Set progress bar length

`--nolearn` - Skip keybindings display on launch

## Practical Examples

```bash
# Display random art with a 25-minute timer
arttime --random -g 25m

# Show specific art with custom text
arttime -a myart -t "Focus Time"

# Set multiple sequential timers (Pomodoro: 25min work, 5min break)
arttime -g "25m;5m"

# Use 24-hour format with dark theme
arttime --random --hours 24 --theme dark

# Create timer with loop (repeat 3 times)
arttime -g "25m;5m;3"

# Customize progress bar appearance
arttime -g 30m --pa "." --pb "#" --pl 50
```

## Important Notes

- Art files must be in arttime's artdir collection (use `-a` or `-b` for available names)
- Timer format supports minutes (m), seconds (s), and combinations (e.g., "5m30s")
- Color values range from 0-15; consult theme documentation for specific colors
- Progress bar customization useful for fitting terminal width constraints
- Full manual available with `arttime -m` or `man arttime`
