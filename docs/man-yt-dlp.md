# yt-dlp

Download videos from YouTube and 1000+ other sites.

## Common Use Cases

- Download a single video: `yt-dlp URL`
- Download entire playlist: `yt-dlp https://www.youtube.com/playlist?list=PLxxx`
- Extract audio only as MP3: `yt-dlp -x --audio-format mp3 URL`
- Download best available quality: `yt-dlp -f best URL`
- Save with custom filename: `yt-dlp -o "%(title)s.%(ext)s" URL`

## Essential Flags

- `-f, --format` - Video format/quality to download (e.g., `best`, `worst`, or format codes)
- `-x, --extract-audio` - Extract audio track from video
- `--audio-format FORMAT` - Convert audio to specified format (mp3, aac, opus, vorbis, etc.)
- `-o, --output TEMPLATE` - Output filename template; supports field names like `%(title)s`, `%(uploader)s`
- `-w, --no-overwrites` - Do not overwrite existing files
- `-c, --continue` - Resume partially downloaded files (default behavior)
- `-i, --ignore-errors` - Continue downloading if errors occur
- `-I, --playlist-items ITEMS` - Download specific playlist items (e.g., `1:3` for items 1-3)
- `--write-thumbnail` - Download and save video thumbnail image
- `--write-description` - Write video description to `.description` file
- `--write-info-json` - Write metadata to `.info.json` file
- `-r, --limit-rate RATE` - Limit download speed (e.g., `50K`, `4.2M`)
- `-N, --concurrent-fragments N` - Number of fragments to download concurrently
- `--list-extractors` - Show all supported video sites
- `-U, --update` - Check for yt-dlp updates

## Practical Examples

```bash
# Download video with best quality
yt-dlp "https://www.youtube.com/watch?v=dQw4w9WgXcQ"

# Extract audio as MP3
yt-dlp -x --audio-format mp3 "https://www.youtube.com/watch?v=dQw4w9WgXcQ"

# Download first 5 videos from playlist
yt-dlp -I 1:5 "https://www.youtube.com/playlist?list=PLxxx"

# Download with custom filename including uploader
yt-dlp -o "%(uploader)s - %(title)s.%(ext)s" URL

# Download all subtitles and thumbnail
yt-dlp --write-sub --write-thumbnail URL

# Download with rate limit of 500KB/s
yt-dlp -r 500K URL

# Download and keep metadata files
yt-dlp --write-info-json --write-description URL
```

## Important Notes

- Specify URLs as arguments; multiple URLs can be provided
- Use `-a FILE` to read URLs from a batch file (one per line)
- Format codes vary by site; use `yt-dlp -F URL` to list available formats
- Output template supports various fields: see `yt-dlp --help` for complete list
- Video/audio postprocessing requires ffmpeg to be installed
- Some sites require authentication; use `--cookies FILE` or `--cookies-from-browser BROWSER`
- Archive mode with `--download-archive FILE` tracks downloaded videos to avoid duplicates
