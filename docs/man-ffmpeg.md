# ffmpeg

**Universal media converter** - Converts, encodes, and transcodes audio, video, and multimedia files.

## Common Use Cases

- Convert video formats (e.g., MP4 to WebM, MKV to MP4)
- Extract or re-encode audio from video files
- Resize, crop, or apply filters to video streams
- Adjust frame rate, bitrate, and codec settings
- Combine multiple input files or extract segments by duration/timestamp

## Essential Flags

| Flag | Description |
|------|-------------|
| `-i <file>` | Specify input file (required, can be used multiple times) |
| `-c <codec>` | Select encoder/decoder for streams; use `copy` to avoid re-encoding |
| `-f <fmt>` | Force input/output container format (auto-detected by default) |
| `-vcodec <codec>` | Select video codec (alias for `-c:v`) |
| `-acodec <codec>` | Select audio codec (alias for `-c:a`) |
| `-r <rate>` | Override input framerate or convert to specified output framerate |
| `-b:v <bitrate>` | Set video bitrate (e.g., `1M` for 1 Mbps) |
| `-b:a <bitrate>` | Set audio bitrate |
| `-ss <time>` | Start transcoding at specified time (HH:MM:SS format) |
| `-t <duration>` | Stop transcoding after specified duration |
| `-y` | Overwrite output files without prompting |
| `-n` | Never overwrite output files |
| `-vn` | Disable video stream |
| `-an` | Disable audio stream |
| `-vf <filter>` | Apply video filters (alias for `-filter:v`) |
| `-af <filter>` | Apply audio filters (alias for `-filter:a`) |

## Practical Examples

**Convert MP4 to WebM with VP9 codec:**
```bash
ffmpeg -i input.mp4 -c:v libvpx-vp9 -c:a libopus output.webm
```

**Extract 30 seconds of video starting at 1:00:**
```bash
ffmpeg -i input.mp4 -ss 00:01:00 -t 30 output.mp4
```

**Copy video stream without re-encoding, re-encode audio to AAC:**
```bash
ffmpeg -i input.mkv -c:v copy -c:a aac output.mp4
```

**Resize video to 1280x720 and set framerate to 30fps:**
```bash
ffmpeg -i input.mp4 -vf scale=1280:720 -r 30 output.mp4
```

**Extract audio as MP3:**
```bash
ffmpeg -i input.mp4 -c:a libmp3lame -q:a 4 output.mp3
```

**Set video bitrate to 5 Mbps and audio to 192 kbps:**
```bash
ffmpeg -i input.mp4 -b:v 5M -b:a 192k output.mp4
```

**Overwrite output without confirmation:**
```bash
ffmpeg -y -i input.mp4 output.mp4
```

## Important Notes

- Use `-c copy` to skip re-encoding when format is compatible (much faster)
- Stream specifiers like `:v` (video) and `:a` (audio) target specific stream types
- Use `-h`, `-h long`, or `-h full` to see additional help topics
- Output filename determines format unless `-f` is specified explicitly
- Time format: `HH:MM:SS` or seconds (e.g., `30` for 30 seconds)
- Use `-stats` to monitor encoding progress
