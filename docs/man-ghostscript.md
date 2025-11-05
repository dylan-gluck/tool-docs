# Ghostscript (gs) - tldr Guide

**Ghostscript** is a PostScript and PDF language interpreter and previewer. It reads PostScript/PDF files, executes them, and outputs to various devices (printers, files, display, etc.).

## Common Use Cases

- Convert PDF/PostScript files to other formats (PNG, JPEG, TIFF, etc.)
- Print PostScript/PDF documents to printers
- Extract information about PostScript/PDF files (bounding boxes)
- Preview PostScript/PDF files on screen
- Batch process multiple PostScript/PDF files

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-sDEVICE=<device>` | Set output device (e.g., `pdfwrite`, `png16m`, `jpeg`, `eps2write`) |
| `-sOutputFile=<file>` | Specify output filename (use `%d` for page numbering, `-` for stdout) |
| `-r<xres>x<yres>` | Set output resolution in DPI (e.g., `-r300x300`) |
| `-q` | Quiet mode: suppress startup messages |
| `-dNOPAUSE` | Disable pause after each page (useful for batch processing) |
| `-sPAPERSIZE=<size>` | Set paper size (a4, letter, legal, etc.) |
| `-g<width>x<height>` | Set device width and height in pixels |
| `-dSAFER` | Enable safer mode (now default; restricts file operations) |
| `-I<directories>` | Add directories to search path for library files |
| `-dNODISPLAY` | Suppress output device initialization (debugging) |

## Practical Examples

**Convert PDF to PNG images:**
```bash
gs -sDEVICE=png16m -r300x300 -sOutputFile=output-%d.png input.pdf
```

**Extract bounding box from PostScript file:**
```bash
gs -sDEVICE=bbox document.ps
```

**Convert PostScript to PDF:**
```bash
gs -sDEVICE=pdfwrite -sOutputFile=output.pdf input.ps
```

**Print PostScript file to printer:**
```bash
gs -sDEVICE=ps2write -sOutputFile=%pipe%lpr document.ps
```

**Convert PDF to grayscale:**
```bash
gs -sDEVICE=pdfwrite -dGrayImage -sOutputFile=gray.pdf input.pdf
```

**View PDF on screen (X11):**
```bash
gs -sDEVICE=x11 document.pdf
```

## Important Notes

- **SAFER mode is default** (10.04.0+): Use `-dNOSAFER` to disable security restrictions (debugging only)
- **Device selection**: Use `gs -h` to list all available devices on your system
- **Resolution**: Higher `-r` values produce better quality but larger files
- **Batch processing**: Use `%d` in `-sOutputFile` for multi-page output (e.g., `-sOutputFile=page%02d.png`)
- **Standard output**: Use `-sOutputFile=-` or `-sOutputFile=%stdout%` with `-q` to pipe output
- **Fonts**: Ghostscript includes many fonts; use `GS_FONTPATH` environment variable to add custom font directories
- **Interactive mode**: Ghostscript enters interactive mode after processing files unless `-` is used to read from stdin
