# backgroundremover - Remove backgrounds from images

Remove background from images automatically using deep learning models.

## Common Use Cases

- Remove background from product photos for e-commerce
- Create transparent PNG images from solid background photos
- Batch process multiple images with consistent background removal
- Generate images suitable for overlay on different backgrounds
- Create profile pictures with transparent backgrounds

## Essential Flags

`-i, --input <path>`
Input image file path to process

`-o, --output <path>`
Output file path for the processed image with background removed

`-m, --model <name>`
Specify the model to use (default: u2net, alternatives: u2netp, deeplabv3)

`-b, --blur <pixels>`
Apply blur effect to edges (default: 0)

`-t, --threshold <value>`
Alpha threshold for background detection (0-255, default: 127)

`--preview`
Generate preview image without saving final output

`-f, --format <type>`
Output image format (png, jpg, webp)

`-q, --quality <level>`
Output quality for lossy formats (1-100, default: 95)

## Practical Examples

Remove background from a single image:
```bash
backgroundremover -i photo.jpg -o photo_transparent.png
```

Batch process images with specific model:
```bash
backgroundremover -i input.jpg -o output.png -m u2netp
```

Create output with blur effect on edges:
```bash
backgroundremover -i portrait.jpg -o portrait_clean.png -b 5
```

Generate WebP output with quality setting:
```bash
backgroundremover -i image.jpg -o image.webp -f webp -q 90
```

Preview result before saving:
```bash
backgroundremover -i photo.jpg --preview
```

Adjust alpha threshold for finer edge control:
```bash
backgroundremover -i image.jpg -o output.png -t 100
```

## Important Notes

- Output PNG files are created with transparency by default
- DeepLabV3 model is slower but provides better semantic segmentation for complex scenes
- U2Net models are faster and better for general purpose background removal
- Blur effect helps feather edges for smoother compositing
- JPEG output will composite transparent areas as white; use PNG for transparency
- Processing time varies based on image size and selected model
- Ensure sufficient GPU memory for larger images with DeepLabV3 model
