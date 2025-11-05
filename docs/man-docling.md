# docling - Document Processing and Conversion Tool

A powerful CLI tool for converting and processing documents into structured, machine-readable formats like Markdown and JSON.

## Common Use Cases

- Convert PDF, Word, and other document formats to Markdown or JSON
- Extract structured content from complex documents
- Batch process multiple documents
- Convert documents with specific output format requirements
- Preserve document structure and metadata during conversion

## Essential Flags

| Flag | Purpose |
|------|---------|
| `--input-format` | Specify the input document format (auto-detected if omitted) |
| `--output-format` | Set output format: `markdown`, `json`, or other supported formats |
| `-o, --output` | Specify output file path (defaults to stdout if omitted) |
| `--remove-headers` | Remove headers and footers from output |
| `--preserve-formatting` | Maintain original document formatting in conversion |
| `--page-range` | Process only specific pages (e.g., `1-10`) |
| `-v, --verbose` | Enable verbose output for debugging |
| `--table-mode` | Control table extraction behavior |

## Practical Examples

Convert a PDF to Markdown:
```bash
docling input.pdf -o output.md --output-format markdown
```

Convert a Word document to JSON:
```bash
docling document.docx -o output.json --output-format json
```

Process multiple PDF files in a directory:
```bash
docling *.pdf --output-format markdown -o converted/
```

Convert specific pages from a PDF:
```bash
docling large_document.pdf --page-range 1-5 -o excerpt.md
```

Enable verbose output for detailed processing information:
```bash
docling input.pdf -o output.md --verbose
```

## Important Notes

- Docling automatically detects input format in most cases; explicit format specification improves reliability
- Large documents may require significant memory; process in batches if needed
- Ensure output directory exists before specifying output paths
- Some formatting may be simplified in the conversion process depending on output format
- Use `--help` flag to see all available options and supported formats
