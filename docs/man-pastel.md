# pastel - Color Palette and Manipulation Tool

A command-line tool for working with color palettes, converting between color formats, and performing color operations like mixing, blending, and analyzing colors.

## Common Use Cases

- Convert colors between different formats (hex, RGB, HSL, etc.)
- Generate color palettes and gradients
- Mix or blend colors together
- Extract dominant colors from images
- Analyze color properties and relationships
- Create complementary and analogous color schemes

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-f, --format` | Output format (hex, rgb, hsl, hsv, lch, oklch) |
| `-s, --show` | Display color preview in terminal |
| `--json` | Output results as JSON |
| `-c, --count` | Number of colors to generate (for gradients/palettes) |
| `--on` | Set background color for color preview |
| `-l, --lighten` | Lighten a color by percentage |
| `-d, --darken` | Darken a color by percentage |
| `-m, --mix` | Mix two colors together |
| `--saturation` | Adjust color saturation |

## Practical Examples

**Convert hex to RGB:**
```bash
pastel convert #FF5733 --format rgb
```

**Display color with preview:**
```bash
pastel show -f hex #FF5733
```

**Generate a 10-color gradient between two colors:**
```bash
pastel gradient -n 10 '#FF5733' '#33FF57'
```

**Mix two colors (50/50 blend):**
```bash
pastel mix '#FF0000' '#0000FF'
```

**Lighten a color by 20%:**
```bash
pastel lighten 0.2 '#FF5733'
```

**Darken a color by 15%:**
```bash
pastel darken 0.15 '#FF5733'
```

**Generate complementary color:**
```bash
pastel complement '#FF5733'
```

**Get color properties as JSON:**
```bash
pastel show --json '#FF5733'
```

## Important Notes

- Colors can be specified in multiple formats: hex (#RGB, #RRGGBB), RGB (rgb(r,g,b)), HSL (hsl(h,s%,l%))
- The `show` command with `-s` flag displays color swatches directly in your terminal
- Percentages for lighten/darken operations range from 0 to 1 (0.2 = 20%)
- JSON output is useful for scripting and integrating with other tools
- Color blindness simulation is available with additional flags for accessibility testing

