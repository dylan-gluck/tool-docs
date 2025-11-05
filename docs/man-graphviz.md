# Graphviz tldr Guide

**Graphviz** is a graph visualization software that converts textual graph descriptions into diagrams. It supports various output formats and layout algorithms for automatic graph arrangement.

## Common Use Cases

- Create flowcharts, network diagrams, and organizational hierarchies
- Visualize data structures, call graphs, and state diagrams
- Generate diagrams from plain-text descriptions (DOT language)
- Export graphs to multiple formats (PNG, PDF, SVG, PostScript, etc.)
- Automatically layout complex graphs using various algorithms

## Essential Flags

- `-Tformat` - Specify output format (png, pdf, svg, ps, gif, etc.)
- `-o outfile` - Write output to a file (default: stdout)
- `-Kdot` - Use dot layout algorithm (hierarchical, default)
- `-Kneato` - Use neato layout (spring model for undirected graphs)
- `-Kcirco` - Use circo layout (circular arrangement)
- `-Gsplines=curved` - Control edge line styles
- `-Nshape=box` - Set default node shape
- `-Ecolor=red` - Set default edge color
- `-Gsize=8,6` - Set canvas size in inches

## Practical Examples

**Create PNG from DOT file:**
```bash
dot -Tpng graph.dot -o output.png
```

**Generate SVG diagram:**
```bash
dot -Tsvg input.dot -o diagram.svg
```

**Simple flowchart:**
```bash
echo 'digraph { A -> B -> C; }' | dot -Tpng > chart.png
```

**Circular layout:**
```bash
circo -Tpdf graph.dot -o output.pdf
```

**Styled nodes and edges:**
```bash
dot -Tpng -Nshape=box -Ecolor=blue graph.dot -o styled.png
```

**Convert between formats:**
```bash
dot -Tsvg input.png.dot | neato -Tpdf > output.pdf
```

## Important Notes

- Graphviz includes multiple layout programs: `dot`, `neato`, `circo`, `fdp`, `sfdp`, `twopi`
- The DOT language is the primary input format for describing graphs
- Output defaults to stdout if `-o` is not specified; redirect or specify output file
- Large graphs may require memory; use `sfdp` for massive graphs
- File extension doesn't matter; input format is determined by syntax, not filename
