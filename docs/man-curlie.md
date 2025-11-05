# curlie

Power of curl, ease of use of httpie. Curlie is a wrapper around curl that provides a more user-friendly interface while maintaining all of curl's powerful functionality.

## Common Use Cases

- **Make HTTP requests** with simplified syntax: `curlie GET https://api.example.com`
- **Send JSON data** with automatic formatting: `curlie POST https://api.example.com name=John age=30`
- **Upload files** and manage multipart form data
- **Debug HTTP requests** with verbose output and header inspection
- **Handle authentication** with multiple methods (Basic, Digest, OAuth2, etc.)

## Essential Flags

- `-X, --request <method>` — Specify HTTP method (GET, POST, PUT, DELETE, etc.)
- `-H, --header <header>` — Pass custom headers to server
- `-d, --data <data>` — Send HTTP POST data
- `-b, --cookie <data|filename>` — Send cookies or load from file
- `-u, --user <user:password>` — Server user and password authentication
- `-i, --include` — Include response headers in output
- `-L, --location` — Follow HTTP redirects
- `-f, --fail` — Fail fast with no output on HTTP errors
- `-o, --output <file>` — Write output to file instead of stdout
- `-v, --verbose` — Make operation more verbose with debug info
- `-s, --silent` — Silent mode (no progress or error info)
- `-k, --insecure` — Allow insecure server connections (skip SSL verification)

## Practical Examples

```bash
# Simple GET request
curlie https://api.example.com

# POST with JSON data
curlie POST https://api.example.com name=John email=john@example.com

# Add custom headers
curlie GET https://api.example.com -H "Authorization: Bearer token123"

# Basic authentication
curlie GET https://api.example.com -u username:password

# Follow redirects and show headers
curlie GET https://example.com -L -i

# Save response to file
curlie GET https://example.com -o response.json

# Upload file with multipart form data
curlie -F "file=@document.pdf" https://example.com/upload

# Verbose output for debugging
curlie GET https://api.example.com -v
```

## Important Notes

- Curlie is based on curl and supports nearly all curl options
- Use `-h <category>` to get help for specific option categories (auth, http, proxy, etc.)
- The syntax is similar to httpie but provides direct access to curl's full power
- Request items are interpreted in order, so order matters for form data and headers
- Use `--fail` flag to exit with error status on HTTP 4xx/5xx responses
- For sensitive data, avoid passing passwords in command line; use environment variables or `.netrc` file instead
