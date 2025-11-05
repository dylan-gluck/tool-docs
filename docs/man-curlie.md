# curlie - HTTP CLI with curl and http-prompt Integration

`curlie` is a CLI tool that provides a user-friendly interface for making HTTP requests. It's a wrapper around curl that simplifies request building with interactive prompts and intuitive syntax, combining the power of curl with the ease of httpie.

## Common Use Cases

- Making quick HTTP requests from the command line
- Building and testing API endpoints interactively
- Debugging HTTP requests with detailed request/response inspection
- Exploring APIs without remembering complex curl syntax
- Saving and reusing request configurations

## Essential Flags

- `-X, --request METHOD` - Specify HTTP method (GET, POST, PUT, DELETE, etc.)
- `-H, --header` - Add custom headers to the request
- `-d, --data` - Send request body data (JSON, form data, etc.)
- `-b, --data-binary` - Send binary data in request body
- `-i, --include` - Show response headers along with body
- `-I, --head` - Fetch headers only (HEAD request)
- `-L, --location` - Follow redirects automatically
- `-v, --verbose` - Show detailed request/response information
- `-o, --output FILE` - Save response to a file
- `-F, --form` - Send form data (multipart/form-data)

## Practical Examples

```bash
# Simple GET request
curlie https://api.example.com/users

# POST with JSON data
curlie -X POST https://api.example.com/users -d '{"name": "John", "email": "john@example.com"}'

# Add custom headers
curlie -H "Authorization: Bearer token123" https://api.example.com/data

# Show response headers
curlie -i https://api.example.com/status

# Follow redirects and show verbose output
curlie -L -v https://example.com/redirect

# PUT request with data
curlie -X PUT https://api.example.com/users/123 -d '{"status": "active"}'

# Send form data
curlie -F "file=@/path/to/file" https://api.example.com/upload
```

## Important Notes

- `curlie` requires curl to be installed and available on your system
- By default, curlie sends GET requests if no method is specified
- JSON data can be passed directly without quotes on simpler requests
- Use `--help` to see all available options
- Curlie respects curl's configuration files and environment variables
- For complex interactive workflows, consider using the interactive mode features

