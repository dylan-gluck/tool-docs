# skate

A personal key-value store for command-line access to persistent data.

## Common Use Cases

- Store and retrieve configuration values or secrets
- Maintain a simple database of key-value pairs
- Share data between scripts or shell sessions
- Read values from files or stdin
- Organize data across multiple databases

## Essential Flags

| Flag | Description |
|------|-------------|
| `--version` | Display version information |
| `--help` | Show help text |
| `-b, --show-binary` | Print binary values (get, list) |
| `-d, --delimiter` | Set separator for key-value output (default: tab) |
| `-k, --keys-only` | List only keys without fetching values |
| `-v, --values-only` | List only values without keys |
| `-r, --reverse` | List in reverse lexicographic order |

## Core Commands

**set KEY[@DB] [VALUE]** — Store a value for a key. Omit VALUE to read from stdin.

**get KEY[@DB]** — Retrieve a value for a key.

**list [@DB]** — Display all key-value pairs in a database.

**delete KEY[@DB]** — Remove a key from a database.

**list-dbs** — Show all available databases.

**delete-db [@DB]** — Delete an entire database.

## Practical Examples

```bash
# Set a simple key-value pair
skate set mykey "myvalue"

# Set a key and read the value from a file
skate set config <./config.txt

# Retrieve a value
skate get mykey

# Store value in a specific database
skate set mykey "myvalue" @production

# List all keys and values with custom delimiter
skate list --delimiter ":"

# List only keys (without fetching values)
skate list --keys-only

# Retrieve a value from a specific database
skate get mykey @production

# Delete a key
skate delete mykey

# Delete an entire database
skate delete-db @production

# List all databases
skate list-dbs
```

## Important Notes

- Use the `@DB` syntax to specify which database to operate on
- If no database is specified, skate uses a default database
- The `set` command can read from stdin, allowing piping of data
- Binary values can be displayed with the `--show-binary` flag
- Keys and values are kept persistent across sessions
