# jq - Command-Line JSON Processor

**jq** is a powerful command-line tool for parsing, filtering, and transforming JSON data. It can select, iterate, reduce, and manipulate JSON documents with a compact expression language.

## Common Use Cases

- **Extract specific fields** from JSON objects or arrays
- **Filter and transform** large JSON datasets
- **Validate and pretty-print** JSON output
- **Convert between JSON structures** and other formats
- **Process JSON streams** from APIs or file sources

## Essential Flags

- `-c` / `--compact-output`: Output compact JSON (one line per object) instead of pretty-printed format
- `-r` / `--raw-output`: Output raw strings without JSON quotes (useful for piping to other tools)
- `-s` / `--slurp`: Read entire input into array and process as single JSON object
- `-n` / `--null-input`: Don't read input; start with null (useful for creating JSON from scratch)
- `-R` / `--raw-input`: Treat input as raw text lines, not JSON
- `-S` / `--sort-keys`: Sort object keys in output
- `-f` / `--from-file`: Read jq filter from file instead of command line
- `-e` / `--exit-status`: Set exit code based on output value (0 for truthy, 1 for false/null)
- `--arg name value`: Pass string variable to filter (accessible as `$name`)
- `--argjson name json`: Pass JSON variable to filter (accessible as `$name`)

## Practical Examples

**Pretty-print and validate JSON:**
```bash
curl https://api.example.com/data | jq '.'
```

**Extract a single field:**
```bash
echo '{"name":"John","age":30}' | jq '.name'
# Output: "John"
```

**Extract with raw output (no quotes):**
```bash
echo '{"name":"John","age":30}' | jq -r '.name'
# Output: John
```

**Access array elements:**
```bash
echo '[1,2,3,4,5]' | jq '.[2]'
# Output: 3
```

**Array slicing:**
```bash
echo '["a","b","c","d","e"]' | jq '.[2:4]'
# Output: ["c", "d"]
```

**Map and transform arrays:**
```bash
echo '[{"price":10},{"price":20}]' | jq 'map(.price) | add'
# Output: 30
```

**Filter objects with conditions:**
```bash
echo '[{"name":"Alice","age":28},{"name":"Bob","age":35}]' | jq '.[] | select(.age > 30)'
```

## Important Notes

- Always quote jq filters in single quotes (`'...'`) to prevent shell interpretation of special characters
- The `.` operator is the identity filter - it represents the current input value
- Pipe filters together with `|` to chain operations (output of one becomes input to next)
- Use `.foo` for simple keys or `.["key"]` for keys with special characters or numbers
- Use `?` suffix (e.g., `.foo?`) to suppress errors when accessing non-existent fields
- Some operations like `map()`, `select()`, and `add()` work on arrays and multiple outputs
- The jq language is powerful - consider reading the full manual for advanced operations
