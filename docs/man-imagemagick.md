# ImageMagick - Image Manipulation and Conversion Tool

ImageMagick is a command-line tool suite for creating, editing, and converting images. The primary command is `convert` (now `magick` in IMv7), which reads one or more input images and applies transformations before writing output.

## Common Use Cases

- Convert between image formats (PNG, JPG, GIF, etc.)
- Resize or scale images to different dimensions
- Apply filters and effects (blur, sharpen, rotate, crop)
- Create thumbnails or optimize images for web
- Combine multiple images or create animations
- Adjust colors, brightness, contrast, and gamma

## Essential Flags

| Flag | Description |
|------|-------------|
| `-resize geometry` | Resize the image to specified dimensions |
| `-quality value` | Set JPEG/PNG compression level (0-100) |
| `-strip` | Remove all profiles and comments from the image |
| `-density geometry` | Set horizontal and vertical image density (DPI) |
| `-gravity type` | Specify text placement (North, South, East, West, Center) |
| `-background color` | Set background color for operations |
| `-fill color` | Set fill color for graphic primitives |
| `-flatten` | Merge multiple layers into a single image |
| `-format "string"` | Output image characteristics in specified format |
| `-verbose` | Print detailed information about the image |

## Practical Examples

```bash
# Convert PNG to JPG with quality setting
convert image.png -quality 85 image.jpg

# Resize image to 800x600 pixels
convert input.jpg -resize 800x600 output.jpg

# Create a thumbnail (200x200, remove profiles)
convert large.jpg -thumbnail 200x200 -strip thumbnail.jpg

# Rotate image 90 degrees clockwise
convert image.jpg -rotate -90 rotated.jpg

# Crop a rectangular region from image
convert photo.jpg -crop 300x300+100+50 cropped.jpg

# Add text annotation to image
convert image.jpg -gravity Center -pointsize 40 -fill white -annotate +0+0 "Hello" annotated.jpg

# Convert to grayscale
convert color.jpg -grayscale Rec709 gray.jpg
```

## Important Notes

- **Deprecated command**: `convert` is deprecated in ImageMagick v7. Use `magick convert` instead.
- **File format detection**: Format is determined by magic number; prefix with format name to specify explicitly (e.g., `ps:image`).
- **Standard I/O**: Use `-` as filename for stdin/stdout.
- **Geometry format**: Most geometry parameters use WIDTHxHEIGHT or WIDTHxHEIGHT+X+Y format.
- **Channel operations**: ImageMagick can separate and manipulate individual color channels.
- **Performance**: Use `-ping` flag to efficiently determine image attributes without full processing.
