# marimo

A Python reactive notebook that runs as an interactive web app. Create, edit, and run notebooks with real-time reactivity and dependency tracking.

## Common Use Cases

- **Create or edit notebooks**: Interactive development environment with live code execution
- **Run notebooks as read-only apps**: Deploy completed notebooks as interactive applications
- **AI-assisted notebook generation**: Generate notebooks from natural language prompts
- **Convert existing notebooks**: Transform Jupyter notebooks, Markdown, or Python files into marimo format
- **Serve notebooks over the network**: Host interactive notebooks accessible via browser with authentication

## Essential Flags

- `--port INTEGER`: Specify the port to run the server on (default: auto-assigned)
- `--host TEXT`: Bind to specific host (default: 127.0.0.1)
- `--headless`: Start server without launching a browser window
- `--token / --no-token`: Enable or disable session-based authentication with token
- `--watch`: Monitor file for changes and reload automatically when saved externally
- `--sandbox / --no-sandbox`: Run notebook in isolated environment with PEP 723 dependency tracking (requires uv)
- `--include-code`: For `run` command only; include source code in the app
- `--proxy TEXT`: Set address of reverse proxy for deployment scenarios
- `--base-url TEXT`: Configure base URL for the server (must start with /)
- `--allow-origins TEXT`: Specify allowed CORS origins; use * for all origins

## Practical Examples

```bash
# Start the marimo editor and create/edit notebooks
marimo edit

# Create or edit a specific notebook file
marimo edit notebook.py

# Run a notebook as a read-only app on port 8080
marimo run --port 8080 notebook.py

# Generate a new notebook from an AI prompt
marimo new "Create a dashboard analyzing sales trends"

# Create an empty notebook and specify host/port
marimo edit --port 3000 --host 0.0.0.0 my_notebook.py

# Run a notebook with file watching and authentication
marimo run --watch --token notebook.py

# Deploy notebook with reverse proxy and custom base URL
marimo run --proxy https://example.com --base-url /notebooks/ notebook.py

# Generate notebook with AI and enable sandboxed mode
marimo new --sandbox "Interactive 3D visualization example"
```

## Important Notes

- Session-based authentication is enabled by default for `edit` command; disabled by default for `run` command
- When using `--sandbox`, dependencies must be declared via PEP 723 inline metadata and requires the `uv` tool
- The `--watch` flag monitors file changes in another editor; use marimo's built-in editor for live reactivity
- Skew protection is enabled by default to prevent version mismatch issues
- `marimo run` accepts URLs; notebooks will be downloaded to temporary files
- Use `--log-level` at the top level to control logging verbosity (debug, info, warn, error, critical)
- Run `marimo --version` to check installed version
