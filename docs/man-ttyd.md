# ttyd

Share a terminal session over the web via WebSocket connection.

## Common Use Cases

- Share a terminal session with remote users via HTTP/HTTPS
- Provide web-based access to command-line tools without SSH
- Create read-only terminal viewers for demonstrations or monitoring
- Run commands in an isolated environment accessible through a web browser
- Restrict terminal access with authentication or allow specific client limits

## Essential Flags

| Flag | Description |
|------|-------------|
| `-p, --port PORT` | Port to listen on (default: 7681, use `0` for random port) |
| `-W, --writable` | Allow clients to write to the TTY (read-only by default) |
| `-c, --credential USER:PASS` | Basic authentication credentials |
| `-u, --uid UID` | User ID to run the command with |
| `-g, --gid GID` | Group ID to run the command with |
| `-w, --cwd PATH` | Working directory for the child program |
| `-i, --interface IF` | Network interface to bind (e.g., `eth0`) or UNIX socket path |
| `-m, --max-clients N` | Maximum concurrent clients (default: 0, unlimited) |
| `-o, --once` | Accept only one client and exit on disconnection |
| `-S, --ssl` | Enable SSL/TLS encryption |

## Practical Examples

```bash
# Share bash shell on port 7681
ttyd bash

# Share with basic authentication
ttyd -c username:password bash

# Listen on specific interface only
ttyd -i 192.168.1.100 -p 8080 bash

# Make terminal writable
ttyd -W bash

# Share read-only shell for one client
ttyd -o bash

# Run specific command (e.g., htop)
ttyd htop

# Enable SSL with certificate
ttyd -S -C /path/to/cert.pem -K /path/to/key.pem bash

# Set working directory
ttyd -w /home/user bash
```

## Important Notes

- **Read-only by default**: Clients cannot write to the TTY unless `-W` flag is used
- **Signal handling**: By default sends SIGHUP (signal 1) when client exits
- **Terminal type**: Reports as `xterm-256color` by default with `-T` to override
- **Browser launch**: Use `-B` to automatically open terminal in default system browser
- **Reverse proxy**: Use `-b` for base path and `-H` for auth header when behind proxy
- **IPv6 support**: Enable with `-6` flag if needed

Visit https://github.com/tsl0922/ttyd for documentation and bug reports.
