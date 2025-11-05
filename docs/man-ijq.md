# ijq - Interactive jq JSON Query Tool

**ijq** is an interactive terminal UI for querying and exploring JSON data with jq syntax. It provides a real-time, user-friendly interface for filtering, transforming, and visualizing JSON files.

## Common Use Cases

- Query JSON files with an interactive preview of results
- Explore complex nested JSON structures visually
- Test and debug jq filters before applying them to scripts
- Transform JSON data interactively with immediate feedback
- Browse API responses or configuration files

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-c`, `--compact-output` | Output results in compact (minified) format |
| `-r`, `--raw-output` | Output raw strings without JSON quotes |
| `-s`, `--slurp` | Read entire input into array before processing |
| `-n`, `--null-input` | Use null as input instead of reading from stdin |
| `-e`, `--exit-status` | Set exit code based on output (false/null = 1) |
| `-j`, `--join-output` | Output raw strings with no newlines |
| `--tab` | Use tabs for indentation instead of spaces |
| `--arg name value` | Set variable `$name` to string `value` |
| `--argjson name json` | Set variable `$name` to JSON value |

## Practical Examples

```bash
# Open a JSON file interactively
ijq file.json

# Query from stdin
cat data.json | ijq

# Extract a nested field with compact output
ijq -c '.users[].email' users.json

# Filter and transform data
ijq '.data | map(select(.active == true))' response.json

# Raw output for strings (no quotes)
ijq -r '.name' person.json

# Use variables in filters
ijq --arg role admin '.users[] | select(.role == $role)' data.json

# Combine multiple filters
ijq '.items[] | select(.price < 100) | {name, price}' catalog.json
```

## Important Notes

- **Interactive Mode**: Press `q` to quit, use arrow keys to navigate, and edit filters directly
- **jq Compatibility**: ijq uses jq syntax, so any valid jq filter works
- **Performance**: Interactive mode updates in real-time as you type filters
- **Large Files**: For very large JSON files, consider pre-filtering with regular jq
- **Streaming**: Works best with valid JSON; use `--slurp` for multiple JSON objects

## Related Tools

- **jq**: The command-line JSON processor that ijq builds upon
- **jnv**: Another interactive jq alternative with different UX
