# Freeze - Syntax Highlighter for Code Screenshots

A tool that generates beautiful, syntax-highlighted code screenshots with support for multiple themes and languages. Perfect for creating visually appealing code snippets for documentation, presentations, and social media.

## Common Use Cases

- Generate syntax-highlighted PNG/SVG screenshots of code snippets
- Create presentation slides with code examples
- Share code on social media with professional formatting
- Document code examples with language-specific highlighting
- Generate code previews for documentation sites

## Essential Flags

| Flag | Description |
|------|-------------|
| `-o, --output` | Output file path (PNG or SVG format) |
| `-l, --language` | Specify the programming language for syntax highlighting |
| `-t, --theme` | Select color theme (e.g., `dracula`, `monokai`, `nord`) |
| `--line-numbers` | Display line numbers in the output |
| `-w, --width` | Set the image width in pixels |
| `-f, --font` | Specify the font family to use |
| `-s, --font-size` | Set the font size for code text |
| `--background` | Set the background color or style |
| `--padding` | Add padding around the code block |
| `-h, --help` | Display help information |

## Practical Examples

**Generate a basic highlighted code screenshot:**
```bash
freeze code.js -o screenshot.png
```

**Create screenshot with explicit language and theme:**
```bash
freeze script.py -l python -t dracula -o output.png
```

**Generate with line numbers and custom dimensions:**
```bash
freeze main.rs -l rust --line-numbers -w 1200 -o rust-snippet.png
```

**Create SVG output with custom styling:**
```bash
freeze -l javascript -t nord -o code.svg --font "Fira Code" --font-size 14
```

**Generate from stdin:**
```bash
cat myfile.go | freeze -l go -o output.png
```

**Add padding and set background:**
```bash
freeze code.js -o output.png --padding 40 --background dark
```

## Important Notes

- Supports multiple output formats: PNG (raster) and SVG (vector)
- Auto-detects language from file extension if `-l` flag not specified
- Popular themes include: `dracula`, `monokai`, `nord`, `github-light`, `solarized-dark`
- Line numbers can be useful for referencing specific code lines in documentation
- SVG output is resolution-independent and ideal for web use
- PNG output is smaller and compatible with all platforms
- Font selection affects both aesthetics and readability of the final image
