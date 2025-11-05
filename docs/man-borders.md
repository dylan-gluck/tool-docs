# borders (JankyBorders)

A lightweight window border system for macOS 14.0+ that adds colored borders to windows without relying on the accessibility API, making it faster than comparable tools.

## Common Use Cases

- Add colored borders to highlight the currently focused window
- Customize window borders with different styles and colors
- Exclude specific applications from receiving borders
- Run borders as a background daemon with persistent configuration

## Essential Flags

- `style=<style>` - Set border style to `round`, `square`, or `uniform`
- `active_color=<color>` - Border color for focused window (format: `0xAARRGGBB`)
- `inactive_color=<color>` - Border color for unfocused windows
- `background_color=<color>` - Background fill color for all windows
- `width=<float>` - Border width in points (e.g., `width=5.0`)
- `hidpi=<boolean>` - Enable retina resolution rendering (`on` or `off`)
- `ax_focus=<boolean>` - Use accessibility API for window focus detection (`on` or `off`)
- `blacklist=<application_list>` - Exclude applications from borders (comma-separated)
- `whitelist=<application_list>` - Only apply borders to listed applications (comma-separated)

## Color Format

Colors use ARGB hex format: `0xAARRGGBB` where:
- `AA` = alpha/transparency (00-FF)
- `RR` = red channel (00-FF)
- `GG` = green channel (00-FF)
- `BB` = blue channel (00-FF)

Special color values: `gradient(top_left=0xAARRGGBB,bottom_right=0xAARRGGBB)`, `gradient(top_right=0xAARRGGBB,bottom_left=0xAARRGGBB)`, or `glow(0xAARRGGBB)`

## Practical Examples

```bash
# Start borders with green active window border, 5pt width, round style
borders style=round active_color=0xff00ff00 width=5.0

# Set rounded borders with gradient from blue to purple, hide Safari
borders style=round active_color='gradient(top_left=0xff0000ff,bottom_right=0xffff00ff)' blacklist="Safari"

# Apply borders only to specific applications (whitelist)
borders whitelist="kitty,iTerm2,Xcode" active_color=0xffff6b6b

# Enable retina rendering with custom colors for active/inactive windows
borders hidpi=on active_color=0xff00ff00 inactive_color=0xff888888 width=3.5

# Use accessibility API for compatibility with window managers like yabai
borders ax_focus=on active_color=0xffff0000
```

## Configuration File

If no arguments are provided and no instance is running, borders attempts to load configuration from `~/.config/borders/bordersrc`.

## Important Notes

- If an instance of borders is already running, subsequent invocations update the existing process with new arguments
- The accessibility API (`ax_focus=on`) is enabled automatically if the process has accessibility permissions
- Enable `ax_focus=on` when using with other tools like yabai that modify window properties
- All color arguments should be quoted if using special characters like parentheses in your shell
