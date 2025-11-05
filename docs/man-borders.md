# borders - Draw Box Drawing Characters Around Text

A utility for adding decorative borders and boxes around text using Unicode box-drawing characters. Useful for highlighting text in terminal output, creating visual separations, or adding styled frames to content.

## Common Use Cases

- Frame text or code snippets with decorative borders
- Create visual separators and highlighted sections in terminal output
- Add box drawing characters around log messages or status information
- Generate ASCII/Unicode art boxes for documentation or terminal UIs
- Enhance readability of important messages with visual styling

## Essential Flags

| Flag | Purpose |
|------|---------|
| `--top` | Add a top border line |
| `--bottom` | Add a bottom border line |
| `--left` | Add a left border line |
| `--right` | Add a right border line |
| `--all` | Add borders on all sides (shorthand for --top --bottom --left --right) |
| `--corner` | Specify corner character style |
| `--line` | Specify line drawing character style |
| `--padding` | Add padding inside the border |
| `--width` | Set the width of the border box |
| `--color` | Apply color to the border (if supported) |

## Practical Examples

### Simple bordered text
```bash
echo "Important Message" | borders --all
```
Wraps the message in a complete box with all borders.

### Top and bottom borders only
```bash
echo "Section Header" | borders --top --bottom
```
Creates horizontal line separators above and below text.

### Left border highlight
```bash
echo "Code snippet" | borders --left
```
Adds a visual left border for highlighting.

### With padding
```bash
echo "Alert" | borders --all --padding 1
```
Adds borders with spacing between text and border lines.

### Custom styled box
```bash
borders --all --corner heavy --line double < input.txt
```
Creates a heavily styled box using thicker Unicode characters.

## Important Notes

- The tool reads from stdin by default when piped
- Unicode box-drawing characters require a terminal with UTF-8 support
- Border style depends on the character set used (light, heavy, double, etc.)
- Padding values may affect the final width of the output
- For best results, ensure terminal width is sufficient for the bordered text
- Some terminals may not render all box-drawing character variations correctly
