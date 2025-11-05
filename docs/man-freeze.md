# freeze

Generate images of code and terminal output.

## Common Use Cases

- **Capture code files as images**: Convert source code to visually styled SVG, PNG, or WebP images
- **Screenshot terminal commands**: Capture and visualize command execution output
- **Create presentations**: Generate code snippets for documentation, blogs, or presentations
- **Customize appearance**: Apply themes, fonts, colors, and styling to code images
- **Interactive configuration**: Use guided setup to configure all options

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-o, --output` | Output location for .svg, .png, or .webp files |
| `-x, --execute` | Capture output of a command execution |
| `-i, --interactive` | Use interactive form for configuration options |
| `-t, --theme` | Theme to use for syntax highlighting |
| `-l, --language` | Language of code file for syntax highlighting |
| `-w, --wrap` | Wrap lines at a specific width |
| `-c, --config` | Base configuration file or template |
| `--window` | Display window controls in output image |
| `-W, --width` | Width of terminal window |
| `-H, --height` | Height of terminal window |

## Practical Examples

```bash
# Generate SVG from a code file
freeze main.go -o code.svg

# Capture command output as image
freeze --execute "ls -la" -o output.svg

# Generate PNG with custom theme
freeze main.go -o code.png -t dracula

# Use interactive configuration
freeze main.go --interactive

# Generate with custom dimensions and window controls
freeze script.py -o output.svg -W 1200 -H 800 --window

# Specify language explicitly with padding
freeze data.txt -o output.svg -l json -p 20
```

## Important Notes

- Output format is determined by file extension (.svg, .png, or .webp)
- The `--execute` flag allows capturing live command output instead of reading from a file
- Window controls can be displayed with the `--window` flag
- Font customization available via `--font.family`, `--font.size`, and `--font.file`
- Shadow, border, and corner radius options available for additional styling
