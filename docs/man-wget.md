# wget - Network downloader for files

A non-interactive network file downloader that retrieves files from the web using HTTP, HTTPS, and FTP protocols. Wget is ideal for scripting, downloading files in the background, and handling large transfers with resume capability.

## Common Use Cases

- Download single files from URLs
- Download entire websites or directory structures recursively
- Resume interrupted downloads
- Download files in the background
- Throttle bandwidth usage
- Download files with authentication

## Essential Flags

- `-O <filename>` - Save downloaded file with a specific name instead of original
- `-c` - Resume partial download (continue if file already exists)
- `-q` - Quiet mode (suppress output messages)
- `-r` - Enable recursive downloading (mirror websites)
- `-l <depth>` - Limit recursion depth when downloading websites
- `-P <directory>` - Set directory prefix where files will be saved
- `-np` - Do not ascend to parent directory when recursing
- `-A <types>` - Accept only certain file types (e.g., `.pdf,.txt`)
- `-R <types>` - Reject certain file types from downloading
- `--limit-rate=<speed>` - Limit download speed (e.g., `100k`, `1m`)

## Practical Examples

```bash
# Download a single file
wget https://example.com/file.pdf

# Download and save with a different filename
wget -O myfile.zip https://example.com/archive.zip

# Resume a partial download
wget -c https://example.com/largefile.iso

# Download an entire website recursively
wget -r https://example.com

# Download only up to 2 levels deep
wget -r -l 2 https://example.com

# Download all PDF files from a website
wget -r -A "*.pdf" https://example.com

# Limit download speed to 500KB/s
wget --limit-rate=500k https://example.com/file.zip

# Download in background and save to specific directory
wget -P ~/Downloads https://example.com/file.tar.gz
```

## Important Notes

- Wget is designed for reliable downloads and handles network interruptions gracefully
- Use `-r` carefully on large websites to avoid excessive server requests
- The `-np` flag prevents descending into parent directories when using `-r`
- Downloaded files are saved to current directory unless `-P` is specified
- Combine `-c` with other flags when resuming partial downloads
- Use `--user-agent` if you encounter 403 errors from strict servers
