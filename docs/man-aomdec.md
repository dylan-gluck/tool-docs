# aomdec

AV1 video decoder that outputs raw YUV frames or processes decoded video streams.

## Common Use Cases

- Decode AV1 video files and extract raw YUV frames
- Convert AV1 video to I420 or YV12 format for processing
- Decode with multi-threading for performance optimization
- Extract per-frame statistics and timing data during decoding
- Process scalable bitstreams and select specific operating points

## Essential Flags

| Flag | Description |
|------|-------------|
| `--codec=<arg>` | Specify codec to use for decoding |
| `--yv12` | Output raw YV12 frames instead of default format |
| `--i420` | Output raw I420 frames instead of default format |
| `--rawvideo` | Output raw YUV frames |
| `-o, --output=<arg>` | Output file name pattern (supports %w, %h, %<n> escape sequences) |
| `-t, --threads=<arg>` | Specify maximum number of threads to use for decoding |
| `--progress` | Display progress information after each frame decodes |
| `--summary` | Show timing summary after decoding completes |
| `--limit=<arg>` | Stop decoding after n frames have been processed |
| `--skip=<arg>` | Skip the first n input frames before decoding |

## Practical Examples

Decode an AV1 file to YV12 format:
```bash
aomdec --yv12 -o output.yuv video.av1
```

Decode with multi-threading and progress display:
```bash
aomdec -t 4 --progress --yv12 -o output.yuv video.av1
```

Decode a limited number of frames and save with pattern:
```bash
aomdec --i420 --limit=100 -o frame_%4d.yuv video.av1
```

Decode and generate per-frame statistics:
```bash
aomdec --framestats=stats.csv -o output.yuv video.av1
```

Decode with timing summary and verbose output:
```bash
aomdec --summary -v video.av1
```

## Important Notes

- Output file patterns support escape sequences: `%w` (width), `%h` (height), `%<n>` (frame number zero-padded)
- If no `-o` option is specified, output is directed to stdout
- Row-based multi-threading can be enabled with `--row-mt=<arg>` (default: 0)
- Use `--keep-going` flag for debugging to continue decoding after errors
- Scalable bitstreams can be processed with `--oppoint=<arg>` to select specific operating points
