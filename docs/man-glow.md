# glow - Render Markdown on the CLI

Glow is a markdown renderer for the terminal that formats markdown files and stdin with beautiful syntax highlighting and layout.

## Common Use Cases

- Render markdown files in the terminal with proper formatting
- Display markdown content from stdin or pipe operations
- Preview README files and documentation in the CLI
- View markdown with syntax highlighting for code blocks
- Format markdown output for terminal display with colors and styling

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-p, --pager` | Pipe output through a pager (less, more, etc.) |
| `-s, --style [style]` | Set color style (dark, light, auto) |
| `-w, --width [width]` | Set output width in characters |
| `--no-pager` | Disable pager output |
| `-l, --local` | Search for markdown files locally |
| `--config [path]` | Specify custom config file location |

## Practical Examples

**View a markdown file with syntax highlighting:**
```bash
glow README.md
```

**Render markdown and pipe through less:**
```bash
glow README.md --pager
```

**View markdown from stdin:**
```bash
cat document.md | glow
```

**Render with specific terminal width:**
```bash
glow README.md --width 100
```

**Use light color style:**
```bash
glow README.md --style light
```

**Search and display local markdown files:**
```bash
glow --local
```

## Important Notes

- Glow automatically detects terminal width if `--width` is not specified
- Syntax highlighting works best with code blocks marked with language identifiers
- The `--pager` flag is useful for long documents that exceed terminal height
- Glow respects your terminal's color capabilities and will adjust output accordingly
- Output quality depends on terminal font and color support (256-color or true color preferred)
