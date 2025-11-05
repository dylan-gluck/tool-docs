# lftp - Sophisticated File Transfer Program

lftp is a command-line file transfer client that supports FTP, SFTP, HTTP, and other protocols. It offers advanced features like job scheduling, simultaneous connections, and bookmarks.

## Common Use Cases

- Transfer files to/from remote FTP/SFTP servers
- Download files using HTTP protocol
- Execute multiple commands in batch mode
- Automate file transfers with scripts
- Connect to bookmarked sites with saved credentials

## Essential Flags

| Flag | Description |
|------|-------------|
| `-c <cmd>` | Execute commands and exit (non-interactive mode) |
| `-f <file>` | Execute commands from a file and exit |
| `-e <cmd>` | Execute command just after selecting/connecting |
| `-u <user>[,<pass>]` | Specify username and optional password for authentication |
| `-p <port>` | Use specific port for connection |
| `-s <slot>` | Assign connection to a named slot |
| `-d` | Enable debugging mode for troubleshooting |
| `--norc` | Skip executing rc files from home directory |
| `--help` | Display help information |
| `--version` | Display lftp version |

## Practical Examples

```bash
# Connect to an FTP server interactively
lftp ftp.example.com

# Connect with username and password
lftp -u user,password ftp.example.com

# Execute single command and exit
lftp -c "open ftp.example.com; ls"

# Execute commands from a script file
lftp -f commands.txt

# Connect to SFTP server on custom port
lftp -p 2222 sftp://user@host

# Execute command immediately after connecting
lftp -u user -e "ls; quit" ftp.example.com

# Connect to a saved bookmark
lftp bookmark_name
```

## Important Notes

- lftp supports multiple protocols: FTP, SFTP, HTTP, HTTPS, and more
- Commands can be chained together with semicolons in interactive mode
- The `open` command is used to connect to a site
- Use `quit` or `bye` to exit lftp
- Configuration files (rc files) are executed from the home directory unless `--norc` is used
- Bookmarks allow storing connection details for frequently used sites

