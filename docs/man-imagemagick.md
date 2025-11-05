# ImageMagick - Image Processing Toolkit

**One-line description**: Convert, edit, and compose images in multiple formats with advanced image manipulation capabilities.

## Common Use Cases

- Convert images between different formats (PNG, JPG, GIF, WebP, etc.)
- Resize, crop, and rotate images
- Apply effects, filters, and transformations
- Create thumbnails and batch process multiple images
- Combine and layer multiple images together

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-format <format>` | Specify output image format (jpg, png, gif, webp, etc.) |
| `-resize <geometry>` | Resize image to specified dimensions (e.g., 800x600) |
| `-crop <geometry>+<x>+<y>` | Crop image to specified size at given offset |
| `-rotate <angle>` | Rotate image by specified degrees |
| `-quality <level>` | Set compression quality for JPEG/WebP (0-100) |
| `-strip` | Remove color profile and metadata |
| `-interlace <type>` | Use interlaced output (Line, Plane, Partition) |
| `-define <property>=<value>` | Set format-specific properties |
| `-compose <method>` | Set composition method for layering images |
| `-background <color>` | Set background color for transparency |

## Practical Examples

**Convert image format:**
```bash
convert input.png output.jpg
```

**Resize image maintaining aspect ratio:**
```bash
convert input.jpg -resize 800x600 output.jpg
```

**Resize and optimize for web:**
```bash
convert input.png -resize 1200x -quality 85 -strip output.jpg
```

**Crop image (width x height + x offset + y offset):**
```bash
convert input.jpg -crop 400x300+100+50 output.jpg
```

**Create thumbnail and convert format:**
```bash
convert input.png -thumbnail 200x200 thumb.jpg
```

**Rotate and adjust quality:**
```bash
convert input.jpg -rotate 90 -quality 90 rotated.jpg
```

**Batch convert multiple PNG files to JPG:**
```bash
for file in *.png; do convert "$file" "${file%.png}.jpg"; done
```

## Important Notes

- ImageMagick's main commands are `convert`, `identify`, `mogrify`, and `composite`
- Use `convert` for most tasks; it's the standard tool for image manipulation
- Use `identify` to inspect image properties without modifying
- The `-resize` flag uses an aspect ratio filter; use `!` to force exact dimensions: `-resize 800x600!`
- Remove metadata with `-strip` to reduce file size
- Batch operations with `mogrify` modify files in-place; use `convert` to preserve originals
- Use `-define` for advanced format options (e.g., `-define jpeg:dct-method=float`)
