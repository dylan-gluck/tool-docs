# Tesseract OCR - tldr Guide

**Tesseract** is an open-source Optical Character Recognition (OCR) engine that extracts text from images and PDFs.

## Common Use Cases

- Extract text from scanned documents or images
- Convert image-based PDFs to searchable text
- Batch process multiple images for text extraction
- Process images in multiple languages
- Generate searchable PDFs with embedded text layers

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-l LANG` | Specify language(s) for OCR (e.g., `eng`, `fra`, `deu+fra` for multiple) |
| `--psm N` | Page Segmentation Mode (0-13; 3=auto, 6=single block, 11=sparse text) |
| `--oem N` | OCR Engine Mode (0=legacy, 1=neural, 2=both; default=3) |
| `-c VAR=VAL` | Set configuration variables (e.g., `tessedit_create_pdf=1`) |
| `pdf` | Output format for searchable PDF files |

## Practical Examples

**Extract text from an image to stdout:**
```bash
tesseract image.png stdout
```

**Save extracted text to a file:**
```bash
tesseract document.png output
# Creates output.txt
```

**OCR French document:**
```bash
tesseract invoice.png output -l fra
```

**Process image in multiple languages:**
```bash
tesseract multilang.png output -l eng+fra+deu
```

**Generate searchable PDF:**
```bash
tesseract scanned.png output pdf -c tessedit_create_pdf=1
# Creates output.pdf with embedded text
```

**Batch process multiple images:**
```bash
for img in *.png; do tesseract "$img" "${img%.png}"; done
```

**Use neural OCR engine with sparse text mode:**
```bash
tesseract document.png output --oem 1 --psm 11
```

## Important Notes

- Language data files must be installed (usually in `/usr/share/tesseract-ocr/tessdata/`)
- Use `tesseract --list-langs` to see available languages
- Page Segmentation Mode significantly affects accuracy - experiment with different modes
- For best results, ensure images are high contrast and at least 300 DPI
- Output format defaults to `.txt` unless otherwise specified
- PDF output requires additional configuration or `pdf` suffix
