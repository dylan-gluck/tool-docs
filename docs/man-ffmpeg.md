# ffmpeg - Quick Reference Guide

**ffmpeg** is a powerful multimedia framework that handles video/audio conversion, encoding, streaming, and processing with support for hundreds of formats and codecs.

## Common Use Cases

- Convert video between different formats and codecs
- Extract audio from video files
- Resize, crop, and rotate video content
- Merge/concatenate audio and video files
- Apply filters and effects to multimedia
- Stream to live platforms or save locally

## Essential Flags

- `-i <input>` - Specify input file (required; can be used multiple times)
- `-c:v <codec>` - Select video codec (e.g., libx264, libx265, mpeg4)
- `-c:a <codec>` - Select audio codec (e.g., aac, libmp3lame, libopus)
- `-b:v <bitrate>` - Set video bitrate (e.g., 1M, 5000k)
- `-b:a <bitrate>` - Set audio bitrate (e.g., 192k)
- `-r <fps>` - Set frame rate (e.g., 24, 30, 60)
- `-s <resolution>` - Resize video (e.g., 1920x1080, 640x480)
- `-t <duration>` - Limit output duration (e.g., 10, 00:01:30)
- `-ss <time>` - Seek to start position (e.g., 10, 00:00:30)
- `-f <format>` - Force output format (e.g., mp4, webm, mov)

## Practical Examples

**Convert MP4 to H.265 (HEVC) with quality preset:**
```bash
ffmpeg -i input.mp4 -c:v libx265 -preset medium -crf 23 output.mp4
```

**Extract audio from video as MP3:**
```bash
ffmpeg -i video.mp4 -q:a 0 -map a output.mp3
```

**Resize video to 1280x720:**
```bash
ffmpeg -i input.mp4 -s 1280x720 -c:a copy output.mp4
```

**Extract first 30 seconds of video:**
```bash
ffmpeg -i input.mp4 -t 30 -c:v copy -c:a copy output.mp4
```

**Concatenate multiple videos:**
```bash
ffmpeg -f concat -safe 0 -i filelist.txt -c copy output.mp4
# filelist.txt contains: file 'video1.mp4' \n file 'video2.mp4'
```

**Convert to WebM with VP9 codec:**
```bash
ffmpeg -i input.mp4 -c:v libvpx-vp9 -b:v 1M -c:a libopus output.webm
```

## Important Notes

- Use `-c copy` to skip re-encoding and speed up processing (copies streams as-is)
- The `-crf` flag (0-51) controls quality for libx264/libx265; lower = better quality but larger file
- FFmpeg processes input files in order; output options apply to the next output file
- Use `-y` to overwrite output files without prompting, `-n` to prevent overwriting
- Processing can be CPU-intensive; use `-preset` options to balance quality and speed
- Always verify output before deleting source files
