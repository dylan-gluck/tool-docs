# ttyd - Share Your Terminal Over the Web

**Description**: ttyd is a simple command-line tool that shares your terminal over the web. It converts your shell into a web-based terminal that others can access through a browser, making remote terminal access easy without SSH.

## Common Use Cases

- Share a terminal session with colleagues in real-time for pair programming
- Provide remote terminal access to team members without SSH setup
- Demonstrate or teach shell commands interactively in a browser
- Create a web-based command-line interface for applications
- Enable terminal access from restricted networks that block SSH

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-p, --port <port>` | Specify the port to listen on (default: 7681) |
| `-i, --interface <ip>` | Bind to specific IP address (default: 0.0.0.0) |
| `-c, --credential <user:pass>` | Set username and password for authentication |
| `-s, --ssl` | Enable SSL/TLS encryption for secure connections |
| `-C, --ssl-cert <path>` | Path to SSL certificate file |
| `-K, --ssl-key <path>` | Path to SSL private key file |
| `-t, --title <title>` | Set the title displayed in the browser tab |
| `-w, --writable` | Allow terminal input from web clients (default: disabled) |
| `-R, --readonly` | Make terminal read-only for web clients |
| `--max-connection <n>` | Limit maximum concurrent connections |

## Practical Examples

**Start a basic terminal server on default port**:
```bash
ttyd bash
```

**Listen on a specific port with a custom title**:
```bash
ttyd -p 8080 -t "My Terminal" bash
```

**Enable authentication and SSL**:
```bash
ttyd -c user:password -s -C /path/to/cert.pem -K /path/to/key.pem bash
```

**Share terminal on all interfaces with write access enabled**:
```bash
ttyd -i 0.0.0.0 -p 3000 -w bash
```

**Run a specific command (not interactive shell)**:
```bash
ttyd -p 9000 top
```

**Create read-only terminal with connection limit**:
```bash
ttyd -R --max-connection 5 -p 7000 bash
```

## Important Notes

- By default, terminals are **read-only** from the web; use `-w` flag to allow client input
- Always use SSL (`-s`) in production or over untrusted networks
- Authentication credentials (`-c`) should be used when exposing to the internet
- The default port is 7681; use `-p` to change it
- Access the terminal through your browser at `http://localhost:PORT` or `https://` if SSL is enabled
- Binding to `0.0.0.0` makes the service accessible from any network interface
