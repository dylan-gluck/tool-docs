# tesseract

Tesseract is an OCR (Optical Character Recognition) engine that recognizes text from images.

## Common Use Cases

- Extract text from image files for document digitization
- Recognize text in multiple languages simultaneously
- Detect text orientation and script automatically
- Process sparse or irregularly formatted text
- Fine-tune OCR with specific page segmentation and engine modes

## Essential Flags

| Flag | Description |
|------|-------------|
| `-l LANG[+LANG]` | Specify languages for OCR (e.g., `-l eng`, `-l eng+fra`). Must occur before configfile. |
| `--psm PSM\|NUM` | Set page segmentation mode (0-13). Default is 3 (fully automatic, no OSD). |
| `--oem OEM\|NUM` | Set OCR Engine mode: 0 (legacy only), 1 (LSTM only), 2 (combined), 3 (default). |
| `-c VAR=VALUE` | Set config variable value. Multiple `-c` arguments allowed. Must occur before configfile. |
| `--tessdata-dir PATH` | Specify location of tessdata directory. |
| `--dpi VALUE` | Specify DPI for input image. |
| `--user-words PATH` | Specify user words file for custom vocabulary. |
| `--user-patterns PATH` | Specify user patterns file for character patterns. |
| `--loglevel LEVEL` | Set logging level (ALL, TRACE, DEBUG, INFO, WARN, ERROR, FATAL, OFF). |

## Practical Examples

Basic OCR with English:
```bash
tesseract image.png output -l eng
```

OCR with multiple languages:
```bash
tesseract document.png result -l eng+fra+deu
```

Treat image as single line of text:
```bash
tesseract single_line.png output --psm 7
```

Treat image as single word with circle boundary:
```bash
tesseract word.png output --psm 9
```

Use LSTM engine with sparse text detection:
```bash
tesseract scattered_text.png output --oem 1 --psm 11
```

Extract to stdout with config variable:
```bash
tesseract image.png stdout -c tessedit_write_pdf=1
```

## Important Notes

- Options must occur before any configfile arguments
- PSM modes range from 0-13; default (3) works for most documents
- OEM 3 (default) uses the best available engine based on what's installed
- Use `--list-langs` to see available language packs
- Use `--help-psm` and `--help-oem` for detailed mode information
- Output file path cannot include file extension (tesseract adds it automatically)
