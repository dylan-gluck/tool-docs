# lftp - Sophisticated File Transfer Program

**One-line description**: lftp is a powerful FTP/HTTP/SFTP/BitTorrent client with advanced features like mirroring, recursive operations, and parallel transfers.

## Common Use Cases

- Connect to FTP/SFTP servers and navigate remote directories
- Download or upload files and entire directory trees
- Mirror remote directories locally
- Execute parallel transfers for improved performance
- Automate file transfer operations with scripts
- Resume interrupted downloads
- Work with secure SFTP connections

## Essential Flags and Commands

| Flag/Command | Purpose |
|---|---|
| `open [URL]` | Connect to an FTP/SFTP server (e.g., `open ftp://user:pass@host.com`) |
| `get [file]` | Download a single file from remote to local |
| `mget [pattern]` | Download multiple files matching a pattern |
| `put [file]` | Upload a single file from local to remote |
| `mirror [-R] [remote-dir] [local-dir]` | Mirror a remote directory; use `-R` to mirror local to remote |
| `cls` or `ls` | List remote directory contents |
| `cd [dir]` | Change remote working directory |
| `lcd [dir]` | Change local working directory |
| `-e [command]` | Execute command non-interactively (batch mode) |
| `--parallel=N` | Enable N parallel transfers (default is 1) |

## Practical Examples

**Connect to an FTP server and download a file:**
```bash
lftp ftp://user:password@ftp.example.com
lftp> get important.txt
lftp> quit
```

**Non-interactive download with authentication:**
```bash
lftp -e "get file.zip; quit" ftp://user:password@ftp.example.com
```

**Mirror an entire remote directory locally:**
```bash
lftp ftp://user:password@ftp.example.com
lftp> mirror /public_html ./local_backup
```

**Upload files with parallel transfers:**
```bash
lftp ftp://user:password@ftp.example.com
lftp> set net:parallel 4
lftp> mirror -R ./local_dir /remote_dir
```

**SFTP connection (secure):**
```bash
lftp sftp://user:password@host.example.com
lftp> mget *.log
```

**Resume a failed download:**
```bash
lftp ftp://user:password@ftp.example.com
lftp> get -c large_file.iso
```

## Important Notes

- **Credentials in URLs**: Avoid hardcoding passwords in scripts; use `.netrc` file with proper permissions (600) instead
- **Resume transfers**: Use `get -c` or `mget -c` to continue interrupted transfers
- **Interactive vs. batch**: Use `-e` flag for non-interactive scripting; omit it for interactive sessions
- **Parallel transfers**: Set `net:parallel` to a reasonable number (2-8) to avoid overwhelming the server
- **SFTP security**: Prefer SFTP (sftp://) over FTP for secure transfers
- **Connection timeout**: Use `set net:timeout 60` if experiencing connection issues
