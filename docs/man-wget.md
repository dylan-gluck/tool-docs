# wget

GNU Wget is a non-interactive network retriever for downloading files from the web using HTTP, HTTPS, and FTP protocols.

## Common Use Cases

- Download a single file from a URL
- Resume interrupted downloads
- Recursively mirror entire websites
- Download multiple URLs from a list
- Download with authentication and custom headers
- Respect server timestamps and avoid re-downloading unchanged files

## Essential Flags

| Flag | Description |
|------|-------------|
| `-O FILE` | Write downloaded content to FILE instead of default filename |
| `-c` | Resume a partially-downloaded file |
| `-r` | Enable recursive download (follow links) |
| `-l NUMBER` | Set maximum recursion depth (default: 5) |
| `-i FILE` | Read URLs from a file and download them |
| `-nc` | Skip files that already exist locally (no-clobber) |
| `-q` | Quiet mode (no output) |
| `-b` | Go to background after startup |
| `-t NUMBER` | Set number of retries (0 = unlimited) |
| `-T SECONDS` | Set timeout for all connections |
| `-w SECONDS` | Wait between downloads of multiple URLs |
| `-U AGENT` | Set custom User-Agent string |
| `--mirror` | Download entire site (equivalent to `-N -r -l inf`) |
| `-p` | Download all resources needed to display an HTML page |
| `-k` | Convert links in downloaded files to point to local files |
| `-N` | Only download files newer than local versions (timestamping) |
| `-m` | Shortcut for mirroring: `-N -r -l inf --no-remove-listing` |
| `--user=USER` | Set username for HTTP and FTP authentication |
| `--password=PASS` | Set password for HTTP and FTP authentication |
| `-A LIST` | Accept only files with specified extensions (comma-separated) |
| `-R LIST` | Reject files with specified extensions (comma-separated) |
| `-D LIST` | Limit downloads to specified domains (comma-separated) |
| `-H` | Allow recursion across different hosts (span-hosts) |
| `-L` | Follow only relative links |

## Practical Examples

```bash
# Download a single file
wget https://example.com/file.zip

# Download and save with custom filename
wget -O newname.zip https://example.com/file.zip

# Resume a partially downloaded file
wget -c https://example.com/largefile.tar.gz

# Download multiple URLs from a file
wget -i urls.txt

# Mirror an entire website
wget --mirror https://example.com

# Download page and all required resources (images, CSS, JS)
wget -p https://example.com/page.html

# Recursive download with depth limit and convert links to local
wget -r -l 3 -k https://example.com

# Download with authentication
wget --user=myuser --password=mypass https://example.com/secure/file.zip

# Download in background with output to log file
wget -b -o download.log https://example.com/file.zip

# Download only specific file types
wget -r -A "*.pdf,*.doc" https://example.com

# Check if a file exists without downloading it
wget --spider https://example.com/file.zip

# Set custom timeout and retry attempts
wget -t 5 -T 10 https://example.com/file.zip

# Download with speed limit (e.g., 100KB/s)
wget --limit-rate=100k https://example.com/largefile.iso
```

## Important Notes

- By default, wget displays verbose output; use `-q` or `-nv` to reduce verbosity
- Recursive downloads have a default depth of 5 levels; adjust with `-l NUMBER`
- Use `--no-check-certificate` to skip SSL certificate validation (not recommended for production)
- The `--spider` flag downloads nothing—useful for checking URL availability
- Use `-N` (timestamping) to avoid re-downloading files unless the remote version is newer
- For HTTPS, wget supports TLS 1.3 and can be configured via `--secure-protocol=auto`
- Recursive downloads can be restricted by domain (`-D`), directory (`-I`, `-X`), and file type (`-A`, `-R`)
