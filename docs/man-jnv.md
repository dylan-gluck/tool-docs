# jnv

JSON navigator and interactive filter leveraging jq for exploring and filtering JSON data interactively.

## Common use cases

- Navigate and explore JSON file structures interactively
- Filter and transform JSON data using jq syntax within an interactive interface
- Read JSON from files or standard input and apply filters dynamically
- Examine complex nested JSON data with real-time jq filter evaluation

## Essential flags

| Flag | Description |
|------|-------------|
| `-c, --config <CONFIG_FILE>` | Path to a configuration file for jnv settings |
| `--default-filter <DEFAULT_FILTER>` | Sets the default jq filter applied when the interface loads |
| `-V, --version` | Display the version number |
| `-h, --help` | Show help information |

## Practical examples

```bash
# Open and explore a JSON file interactively
jnv data.json

# Read JSON from stdin and navigate it
cat data.json | jnv

# Use a default filter when opening the interface
jnv --default-filter '.users[0]' data.json

# Load with custom configuration
jnv --config ~/.jnvrc data.json

# Explore JSON piped from another command
curl https://api.example.com/data | jnv
```

## Important notes

- When no input file is provided or "-" is specified, jnv reads from standard input
- Filters are applied and evaluated within the interactive interface using jq syntax
- Configuration files can customize jnv behavior across sessions
