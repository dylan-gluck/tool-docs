# backgroundremover

Remove backgrounds from images and videos using deep learning models.

## Common Use Cases

- Remove background from a single image with transparency
- Process video files with background removal and transparency output
- Overlay transparent content over background images or videos
- Batch process folders of images or videos
- Generate transparent GIFs from video files

## Essential Flags

| Flag | Description |
|------|-------------|
| `-m, --model` | Model selection: `u2net`, `u2net_human_seg`, or `u2netp` |
| `-i, --input` | Path to input video or image file |
| `-o, --output` | Path to output file |
| `-if, --input-folder` | Path to folder containing multiple input files |
| `-of, --output-folder` | Path to output folder for batch processing |
| `-bi, --backgroundimage` | Path to background image for overlay |
| `-bv, --backgroundvideo` | Path to background video for overlay |
| `-a, --alpha-matting` | Enable alpha matting for refined edge cutout |
| `-wn, --workernodes` | Number of parallel workers for processing |
| `-gb, --gpubatchsize` | GPU batch size for acceleration |

## Output Format Flags

| Flag | Description |
|------|-------------|
| `-tv, --transparentvideo` | Output transparent video in MOV format |
| `-tov, --transparentvideoovervideo` | Overlay transparent video over another video |
| `-toi, --transparentvideooverimage` | Overlay transparent video over an image |
| `-tg, --transparentgif` | Create transparent GIF from video |
| `-tgwb, --transparentgifwithbackground` | Create transparent GIF with background overlay |
| `-mk, --mattekey` | Output the matte key file |

## Practical Examples

```bash
# Remove background from image
backgroundremover -i input.jpg -o output.png

# Process video with transparent output
backgroundremover -i video.mp4 -tv -o output.mov

# Batch process folder of images
backgroundremover -if ./images -of ./output

# Overlay video on background image
backgroundremover -i video.mp4 -bi background.jpg -toi -o result.mp4

# Use specific model for human segmentation
backgroundremover -m u2net_human_seg -i photo.jpg -o photo_clean.png

# Enable alpha matting for better edges
backgroundremover -i input.jpg -a -o output.png

# Create transparent GIF from video
backgroundremover -i video.mp4 -tg -o animation.gif
```

## Important Notes

- **Model options**: `u2net` is general purpose, `u2net_human_seg` is optimized for human subjects, `u2netp` is a faster variant
- **Alpha matting**: When enabled with `-a`, provides refined edge detection but increases processing time
- **GPU acceleration**: Use `-gb` to adjust batch size based on available VRAM
- **Parallel processing**: `-wn` allows multi-worker processing for faster batch operations
- **Frame control**: Use `-fl` to limit frame processing for testing on large video files
