# anyimg

Generate images using the Google Gemini 2.5 Flash API.

## Common Use Cases

- Generate a single image from a text prompt
- Create multiple image variations in batch mode
- Generate images based on reference images (up to 3)
- Save generated images with custom output paths

## Essential Flags

| Flag | Description |
|------|-------------|
| `--prompt PROMPT` | Text prompt for image generation (required) |
| `--in INPUT_IMAGES` | Comma-separated paths to input images for reference (max 3) |
| `--out OUTPUT_PATH` | Output path for generated image (default: anyimg_<timestamp>.png) |
| `--batch BATCH_COUNT` | Number of images to generate (default: 1) |
| `-h, --help` | Show help message and exit |

## Practical Examples

Generate a single image from a text prompt:
```bash
anyimg --prompt "a serene mountain landscape at sunset"
```

Generate 5 images from the same prompt:
```bash
anyimg --prompt "futuristic city skyline" --batch 5
```

Generate an image using reference images as input:
```bash
anyimg --prompt "similar style portrait" --in reference1.jpg,reference2.jpg
```

Save generated image to a specific path:
```bash
anyimg --prompt "abstract art pattern" --out my_generated_image.png
```

Generate multiple images with custom output path:
```bash
anyimg --prompt "nature scene" --batch 3 --out output_image.png
```

## Important Notes

- The `--prompt` flag is required; all other flags are optional
- Input images are limited to a maximum of 3 files, provided as comma-separated paths
- Without `--out`, images are saved with an automatic timestamp-based filename
- Requires valid Google Gemini 2.5 Flash API credentials to function
