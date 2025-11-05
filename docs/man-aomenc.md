# aomenc

AOM AV1 video encoder for creating high-quality compressed video files.

## Common Use Cases

- Encode raw video to AV1 format with standard quality settings
- Create two-pass encodes for optimal bitrate control
- Transcode video with specific output format (WebM, IVF, OBU)
- Optimize encoding for real-time streaming vs. high-quality archival
- Extract and analyze encoder statistics (PSNR, quantizer histograms)

## Essential Flags

`-o, --output=<arg>` - Output filename (required)

`-w, --width=<arg>` - Frame width in pixels

`-h, --height=<arg>` - Frame height in pixels

`--i420, --i422, --i444, --nv12, --yv12` - Input pixel format (default: i420)

`-b, --bit-depth=<arg>` - Codec bit depth: 8, 10, or 12 (default: 8)

`-p, --passes=<arg>` - Number encoding passes: 1, 2, or 3 (default: 1)

`--target-bitrate=<arg>` - Target bitrate in kbps for rate control

`--end-usage=<arg>` - Rate control mode: vbr, cbr, cq, or q

`--cpu-used=<arg>` - Speed setting (0-6 good mode, 5-12 realtime, 0-9 allintra)

`--tune=<arg>` - Quality metric: psnr, ssim, vmaf, butteraugli, iq, ssimulacra2

## Practical Examples

Encode basic AV1 file:
```bash
aomenc -o output.webm input.raw
```

Two-pass encode with bitrate control:
```bash
aomenc --passes=2 --target-bitrate=2000 --end-usage=vbr -o output.webm input.raw
```

Real-time encoding optimized for speed:
```bash
aomenc --rt --cpu-used=9 -o output.webm input.raw
```

Lossless encoding:
```bash
aomenc --lossless=1 -o output.webm input.raw
```

Specify input format and dimensions:
```bash
aomenc --i420 -w 1920 -h 1080 -o output.webm input.raw
```

Constant quality encoding with VMAF tuning:
```bash
aomenc --end-usage=q --cq-level=30 --tune=vmaf -o output.webm input.raw
```

Output IVF format instead of WebM:
```bash
aomenc --ivf -o output.ivf input.raw
```

## Important Notes

Input must be raw video data in specified pixel format. Use `--passes=2` or `3` for significantly better quality but longer encoding time. The `--cpu-used` parameter trades quality for speed; lower values produce better quality but encode slower. Rate control modes: VBR balances quality and file size, CBR maintains constant bitrate, CQ uses constant quality, Q uses quality-based control.
