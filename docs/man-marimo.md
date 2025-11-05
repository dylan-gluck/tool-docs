# marimo tldr Guide

**marimo** - A reactive Python notebook for building data apps and interactive visualizations with automatic dependency tracking.

## Common Use Cases

- Create interactive data analysis notebooks with reactive cells
- Build data applications with live widgets and real-time updates
- Share interactive notebooks as standalone web applications
- Develop dashboards with automatic recalculation on input changes
- Export notebooks to static HTML or Python scripts

## Essential Flags and Commands

| Command | Purpose |
|---------|---------|
| `marimo edit [file]` | Open or create a notebook in the web editor |
| `marimo run [file]` | Run notebook as a web application |
| `marimo export [file]` | Export notebook to HTML, Python script, or other formats |
| `--help` | Show help for any command |
| `--host` | Specify host address (default: localhost) |
| `--port` | Specify port number (default: 2718) |
| `--no-token` | Disable authentication token |
| `--headless` | Run without opening browser |

## Practical Examples

**Create and edit a new notebook:**
```bash
marimo edit notebook.py
```

**Run a notebook as a web application:**
```bash
marimo run notebook.py
```

**Run on a specific port:**
```bash
marimo run notebook.py --port 3000
```

**Export notebook to HTML:**
```bash
marimo export notebook.py > notebook.html
```

**Export notebook to Python script:**
```bash
marimo export notebook.py --as py > script.py
```

**Run headless (without opening browser):**
```bash
marimo run notebook.py --headless
```

## Important Notes

- marimo notebooks use `.py` files with special syntax for cells
- Cells are automatically reactive - changes in inputs trigger dependent cells to recalculate
- Use `@app.cell` decorator to define cells
- The default port is 2718 unless changed with `--port`
- Notebooks can be shared as HTML files or run as standalone applications
- Authentication tokens are enabled by default for security

