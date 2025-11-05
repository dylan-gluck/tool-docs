# Pandoc tldr

**Pandoc** is a universal document converter that transforms between numerous markup and document formats (HTML, LaTeX, Word, PDF, Markdown, EPUB, and many others).

## Common Use Cases

- Convert Markdown to HTML, PDF, Word, or other formats
- Generate documents from templates with variable substitution
- Combine multiple documents into a single output
- Apply custom filters and transformations during conversion
- Create slideshows, eBooks, and formatted documents

## Essential Flags

| Flag | Description |
|------|-------------|
| `-f FORMAT` / `--from=FORMAT` | Specify input format (markdown, html, latex, docx, etc.) |
| `-t FORMAT` / `--to=FORMAT` | Specify output format (html, pdf, docx, epub, etc.) |
| `-o FILE` / `--output=FILE` | Write output to file instead of stdout |
| `-s` / `--standalone` | Produce standalone document with headers/footers |
| `--template=FILE` | Use custom template for output |
| `-M KEY:VALUE` / `--metadata=KEY:VALUE` | Set document metadata variables |
| `-V KEY:VALUE` / `--variable=KEY:VALUE` | Set template variables |
| `--toc` | Include table of contents |
| `-F PROGRAM` / `--filter=PROGRAM` | Apply custom filter during processing |
| `--citeproc` | Process citations and generate bibliography |

## Practical Examples

```bash
# Convert Markdown to HTML
pandoc input.md -t html -o output.html

# Convert Markdown to PDF (requires LaTeX)
pandoc input.md -t pdf -o output.pdf

# Convert Word document to Markdown
pandoc document.docx -f docx -t markdown -o output.md

# Create standalone HTML with table of contents
pandoc input.md -s --toc -o output.html

# Convert with template and metadata
pandoc input.md -s --template=custom.html -M title="My Doc" -o output.html

# Generate PDF from Markdown with custom CSS
pandoc input.md -t pdf --css=style.css -o output.pdf

# Convert multiple files and merge
pandoc file1.md file2.md -o merged.pdf
```

## Important Notes

- Specify both input format (`-f`) and output format (`-t`) for clarity, especially with ambiguous file extensions
- PDF generation requires a LaTeX installation (texlive or similar)
- Use `--standalone` to create complete documents with proper structure and metadata
- Filters allow advanced document processing; use `-F` or `-L` for Lua filters
- Check available formats with `--list-input-formats` and `--list-output-formats`
