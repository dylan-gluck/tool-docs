# docling-tools

**Purpose**: Convert documents (PDFs, images, etc.) to structured markdown format with intelligent content extraction.

## Common Use Cases

- Convert PDF documents to clean, readable markdown
- Extract structured content from images and scanned documents
- Batch process multiple documents for content migration
- Convert documents to different output formats (JSON, HTML)
- Process documents while preserving layout and formatting information

## Essential Flags

- `--input-file` / `-i`: Specify the input document path (PDF, PNG, JPG, etc.)
- `--output-file` / `-o`: Set the output file path for the converted markdown
- `--format`: Output format (markdown, json, html) - default is markdown
- `--with-metadata`: Include document metadata in the output
- `--page-range`: Process specific pages (e.g., "1-10" or "1,3,5")
- `--ocr`: Enable OCR for scanned documents and images
- `--pipeline`: Specify processing pipeline configuration
- `--output-dir`: Batch process files to output directory
- `--recursive` / `-r`: Process directories recursively when using batch mode

## Practical Examples

**Convert a single PDF to markdown**:
```bash
docling-tools convert --input-file document.pdf --output-file output.md
```

**Process a PDF with OCR enabled**:
```bash
docling-tools convert -i scanned.pdf -o result.md --ocr
```

**Extract specific pages from a PDF**:
```bash
docling-tools convert -i large.pdf -o pages.md --page-range "1-5"
```

**Batch convert all PDFs in a directory**:
```bash
docling-tools convert --input-dir ./documents --output-dir ./markdown
```

**Convert to JSON format with metadata**:
```bash
docling-tools convert -i doc.pdf -o output.json --format json --with-metadata
```

**Process recursively with custom pipeline**:
```bash
docling-tools convert -i ./docs -o ./output -r --pipeline standard
```

## Important Notes

- OCR processing requires additional dependencies and increases conversion time
- Batch mode requires either `--input-dir` or recursive directory processing
- Output format defaults to markdown; specify `--format` to change
- Large PDF files may require significant processing time and memory
- Metadata inclusion increases output file size but preserves document information
- Ensure input files are readable and not corrupted before processing
