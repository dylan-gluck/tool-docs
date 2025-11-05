# yt-dlp tldr Guide

## Overview
yt-dlp is a feature-rich command-line program to download videos from YouTube and other video platforms. It's a maintained fork of youtube-dl with additional features and improvements.

## Common Use Cases
- Download videos from YouTube and 1000+ other platforms
- Extract audio from videos (MP3, M4A, WAV formats)
- Download playlists and channels
- Customize output filename and format
- Post-process videos with FFmpeg

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-f FORMAT` | Specify video format/quality (e.g., `best`, `worst`, `18`) |
| `-o TEMPLATE` | Output filename template (e.g., `%(title)s.%(ext)s`) |
| `-x` | Extract audio only (requires ffmpeg) |
| `-a FILE` | Download videos from a text file with one URL per line |
| `--playlist-items ITEMS` | Download specific playlist items (e.g., `1,3,5` or `1-3`) |
| `-j` | Output as JSON (useful for scripting) |
| `--no-warnings` | Suppress warnings |
| `-q` | Quiet mode (minimal output) |
| `--write-info-json` | Save video metadata as JSON file |
| `--sub-langs LANGS` | Download subtitles for specified languages |

## Practical Examples

**Download best quality video:**
```bash
yt-dlp "https://www.youtube.com/watch?v=dQw4w9WgXcQ"
```

**Download as MP3 audio:**
```bash
yt-dlp -x -f bestaudio "https://www.youtube.com/watch?v=dQw4w9WgXcQ"
```

**Download entire playlist:**
```bash
yt-dlp "https://www.youtube.com/playlist?list=PLxxxxxxxxx"
```

**Download specific playlist items with custom filename:**
```bash
yt-dlp --playlist-items 1-5 -o "%(playlist)s/%(playlist_index)02d - %(title)s.%(ext)s" "https://www.youtube.com/playlist?list=PLxxxxxxxxx"
```

**Download with subtitles:**
```bash
yt-dlp --write-subs --sub-langs en "https://www.youtube.com/watch?v=dQw4w9WgXcQ"
```

**Download and list available formats without saving:**
```bash
yt-dlp -F "https://www.youtube.com/watch?v=dQw4w9WgXcQ"
```

## Important Notes

- Requires Python 3.8+ and ffmpeg for audio extraction
- Format codes change frequently; use `-F` to check available formats
- Some platforms may have age restrictions or require authentication
- Respect copyright and platform terms of service
- Large downloads may take considerable time depending on video length and quality
- Use `%(title)s`, `%(uploader)s`, `%(duration)s` in output template for dynamic filenames
