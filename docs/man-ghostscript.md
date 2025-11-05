# Ghostscript (gs)

PostScript and PDF interpreter for rendering and converting document formats.

## Common Use Cases

- **Convert PDF to images**: Render PDF pages as PNG, JPEG, or other image formats
- **Merge PostScript/PDF files**: Combine multiple documents into a single file
- **Convert to PDF**: Convert PostScript files to PDF format using `ps2pdf` device
- **Print to file**: Output to various printer devices (HP DeskJet, LaserJet, etc.)
- **Extract or modify pages**: Render specific page ranges with custom settings

## Essential Flags

- `-dNOPAUSE` — No pause after each page (continue processing automatically)
- `-dBATCH` — Exit after processing last file (non-interactive mode)
- `-q` — Quiet mode, fewer messages and status output
- `-sDEVICE=<devname>` — Select output device (e.g., `jpeg`, `png16m`, `pdfwrite`)
- `-sOutputFile=<file>` — Specify output file path; use `-` for stdout or `|command` for pipe
- `-g<width>x<height>` — Set page size in pixels (e.g., `-g612x792`)
- `-r<res>` — Set resolution in pixels per inch (e.g., `-r300`)

## Practical Examples

```bash
# Convert PDF to JPEG images (one per page)
gs -dNOPAUSE -dBATCH -sDEVICE=jpeg -sOutputFile=output-%d.jpg input.pdf

# Convert PDF to PNG with 150 DPI resolution
gs -dNOPAUSE -dBATCH -sDEVICE=png16m -r150 -sOutputFile=output.png input.pdf

# Convert PostScript to PDF
gs -dNOPAUSE -dBATCH -sDEVICE=pdfwrite -sOutputFile=output.pdf input.ps

# Merge multiple PDF files
gs -dNOPAUSE -dBATCH -sDEVICE=pdfwrite -sOutputFile=merged.pdf file1.pdf file2.pdf

# Convert PDF to grayscale PNG
gs -dNOPAUSE -dBATCH -sDEVICE=pnggray -sOutputFile=output.png input.pdf

# List available devices
gs -h
```

## Important Notes

- **Version 10.06.0**: Instructions reference GPL Ghostscript 10.06.0
- **Device selection**: Use `-sDEVICE=` to specify output format; `pdfwrite` is commonly used for PDF output
- **Page numbering**: Use `%d` or `%ld` in output filename to embed page numbers
- **Default device**: bbox (bounding box) is the default output device if none specified
- **Input formats**: Supports PostScript (all levels) and PDF input

