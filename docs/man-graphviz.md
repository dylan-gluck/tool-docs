# graphviz (dot)

Graph visualization tool for creating diagrams from text descriptions. Converts DOT language files into various output formats.

## Common Use Cases

- Convert DOT files to image formats (PNG, SVG, PDF)
- Generate directed and undirected graphs
- Create flowcharts, network diagrams, and organizational charts
- Apply custom layout algorithms (hierarchical, circular, spring-based)
- Set global graph attributes and styling

## Essential Flags

| Flag | Description |
|------|-------------|
| `-Tv` | Set output format to `v` (e.g., `-Tpng`, `-Tsvg`, `-Tpdf`) |
| `-ofile` | Write output to specified file |
| `-O` | Auto-generate output filename with format extension (ignores `-o` options) |
| `-Kv` | Use layout engine `v` (dot, neato, fdp, sfdp, etc.) |
| `-Gname=val` | Set graph attribute (e.g., `-Grank=LR`) |
| `-Nname=val` | Set default node attribute |
| `-Ename=val` | Set default edge attribute |
| `-Aname=val` | Set attribute for all (graph, node, edge) |
| `-V` | Print version and exit |
| `-v` | Enable verbose mode |

## Practical Examples

```bash
# Convert DOT file to PNG with default layout
dot -Tpng input.dot -o output.png

# Generate SVG with left-to-right layout
dot -Tsvg -Grank=LR input.dot -o diagram.svg

# Use hierarchical layout engine (neato)
dot -Kneato -Tpng input.dot -o output.png

# Auto-generate output filename
dot -Tpdf -O input.dot

# Set graph attributes on command line
dot -Tpng -Gsize="8,6" input.dot -o output.png

# Verbose output for debugging
dot -v -Tpng input.dot -o output.png
```

## Important Notes

- Default layout engine is `dot` (used in command name); other engines available: `neato`, `fdp`, `sfdp`, `circo`, `twopi`
- The `-O` flag automatically generates output filename and ignores all `-ofile` options
- Graph attributes like `rank=LR` control layout direction
- Use `-V` to check version and available output formats
