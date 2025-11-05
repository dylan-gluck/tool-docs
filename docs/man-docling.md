# docling

Convert documents (PDF, DOCX, PPTX, HTML, images, and more) to structured formats like Markdown, JSON, or HTML with layout analysis and OCR support.

## Common Use Cases

- Convert PDF files to Markdown or JSON with intelligent document structure extraction
- Process document directories in batch with multiple parallel threads
- Extract text from scanned PDFs using OCR (EasyOCR, Tesseract, RapidOCR, or OCRMac)
- Generate HTML output while preserving layout and images
- Enable specialized processing for tables, code, formulas, and pictures with enrichment models

## Essential Flags

**Input/Output Control**
- `--from [format]` - Specify input formats (pdf, docx, pptx, html, image, md, csv, xml, etc.). Defaults to auto-detect.
- `--to [format]` - Specify output format: md, json, html, html_split_page, text, doctags. Defaults to Markdown.
- `--output PATH` - Output directory for results. Defaults to current directory (.).

**OCR & Processing**
- `--ocr / --no-ocr` - Enable/disable OCR for bitmap content. Enabled by default.
- `--force-ocr / --no-force-ocr` - Replace existing text with OCR-generated text for entire content.
- `--ocr-engine TEXT` - Choose OCR engine: easyocr, ocrmac, rapidocr, tesserocr, tesseract. Defaults to easyocr.
- `--ocr-lang TEXT` - Comma-separated language codes for OCR engine (varies by engine).

**Pipeline & Models**
- `--pipeline [standard|vlm|asr]` - Processing pipeline: standard for PDFs/images, vlm for vision models, asr for audio/video.
- `--vlm-model [model]` - Vision model selection (smoldocling, granite_docling, etc.). Defaults to granite_docling.
- `--tables / --no-tables` - Enable/disable table structure extraction. Enabled by default.

**Performance & Output**
- `--num-threads INTEGER` - Number of parallel processing threads. Defaults to 4.
- `--device [auto|cpu|cuda|mps]` - Accelerator device selection. Defaults to auto.
- `--verbose / -v` - Increase verbosity: -v for info, -vv for debug logging.
- `--image-export-mode [placeholder|embedded|referenced]` - Image handling in JSON/Markdown/HTML: embedded as base64 (default), referenced as PNG files, or placeholder-only.

## Practical Examples

Convert a single PDF to Markdown:
```bash
docling document.pdf --to md --output ./output
```

Convert with OCR for scanned documents:
```bash
docling scanned.pdf --ocr --ocr-engine tesseract --ocr-lang eng
```

Batch process an entire directory with 8 threads:
```bash
docling ./documents/ --num-threads 8 --output ./converted
```

Convert to JSON with referenced images:
```bash
docling document.pdf --to json --image-export-mode referenced
```

Use VLM pipeline for complex documents with code enrichment:
```bash
docling complex.pdf --pipeline vlm --enrich-code
```

## Important Notes

- Default output format is Markdown; use `--to` to specify alternatives.
- Image export modes: embedded (base64 strings) is default, referenced creates separate PNG files, placeholder marks positions only.
- OCR is enabled by default; disable with `--no-ocr` for faster processing of digital PDFs.
- Multiple enrichment models available: `--enrich-code`, `--enrich-formula`, `--enrich-picture-classification`, `--enrich-picture-description`.
- PDF backend defaults to dlparse_v2; alternatives available via `--pdf-backend`.
- Remote service connections and external plugins require explicit enabling with `--enable-remote-connections` and `--allow-external-plugins`.
