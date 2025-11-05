# pastel

A command-line tool to generate, analyze, convert and manipulate colors. Supports multiple color formats, color spaces, and provides utilities for color transformation and analysis.

## Common Use Cases

- **Display color information**: Analyze properties of colors in various formats
- **Convert color formats**: Transform colors between hex, RGB, HSL, CMYK, and other representations
- **Generate color gradients**: Create interpolating sequences between multiple colors
- **Manipulate colors**: Lighten, darken, saturate, desaturate, or rotate hue of colors
- **Pick colors interactively**: Use system color picker tools to select colors from screen
- **Generate distinct colors**: Create sets of visually distinct colors for charts and designs

## Essential Commands

| Command | Purpose |
|---------|---------|
| `pastel color [colors]` | Display detailed information about given colors |
| `pastel format [type] [colors]` | Convert colors to specified format (hex, rgb, hsl, cmyk, etc.) |
| `pastel gradient [colors]` | Generate interpolating color sequence between colors |
| `pastel lighten [color]` | Lighten a color by specified amount |
| `pastel darken [color]` | Darken a color by specified amount |
| `pastel saturate [color]` | Increase color saturation |
| `pastel desaturate [color]` | Decrease color saturation |
| `pastel mix [color1] [color2]` | Mix two colors in specified colorspace |
| `pastel random -n [count]` | Generate random colors |
| `pastel pick` | Interactively pick color from screen using system picker |
| `pastel list` | Show available color names |

## Color Format Support

Pastel accepts colors in multiple formats:
- Hex: `#RRGGBB`, `RRGGBB`, `#RGB`
- RGB: `rgb(r, g, b)`, `r,g,b`
- HSL: `hsl(h, s%, l%)`
- Color names: `lightslategray`, `red`, `blue`
- With alpha: `#RRGGBB80`, `rgba(r, g, b, a)`, `hsla(h, s%, l%, a%)`
- Standard input: `-` reads single color from stdin

## Practical Examples

```bash
# Display information about a color
pastel color 556270 4ecdc4 c7f484

# Convert random colors to RGB format
pastel random -n 20 | pastel format rgb

# Generate gradient between two colors with 15 steps
pastel gradient -n 15 555ee4 white d84341

# Gradient using HSL colorspace
pastel gradient --colorspace=HSL ffffcc fd8d3c

# Lighten a color by specified amount
pastel lighten '#778899' 0.2

# Mix two colors in Lab colorspace
pastel mix '#ff0000' '#0000ff'

# Convert hex color to HSL
pastel format hsl '#778899'
```

## Important Notes

- Default format output is hex; specify format type for other representations
- Use `--color-mode` or `-m` to control terminal color output (24bit, 8bit, off, auto)
- Color picker tool selection via `--color-picker` flag (osascript, gpick, xcolor, etc.)
- Gradients default to 10 colors and Lab colorspace; customize with `-n` and `-s` flags
- Colors can be piped via stdin for batch processing
- Use `pastel [COMMAND] --help` for detailed command-specific options
