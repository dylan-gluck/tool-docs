# jq - Commandline JSON Processor

**jq** is a tool for processing JSON inputs by applying filters to transform and extract data from JSON text.

## Common Use Cases

- **Extract fields from JSON**: Extract specific values or nested properties from JSON objects
- **Transform JSON structure**: Reshape JSON data by selecting, mapping, or reformatting fields
- **Pretty-print or compact JSON**: Format JSON output for readability or compression
- **Filter arrays and objects**: Select, sort, or transform array elements and object keys
- **Combine multiple JSON inputs**: Merge and process multiple JSON documents together

## Essential Flags

| Flag | Description |
|------|-------------|
| `-n, --null-input` | Use `null` as the single input value instead of reading from stdin |
| `-r, --raw-output` | Output strings without quotes or escape sequences (unescaped) |
| `-c, --compact-output` | Compact output instead of pretty-printed formatting |
| `-s, --slurp` | Read all inputs into an array and process as single input |
| `-R, --raw-input` | Treat each line as a string instead of parsing as JSON |
| `-S, --sort-keys` | Sort keys of each object in output |
| `-C, --color-output` | Colorize JSON output in supported terminals |
| `-f, --from-file` | Load the filter expression from a file |
| `--arg name value` | Set variable `$name` to string value for use in filter |
| `--argjson name value` | Set variable `$name` to a JSON value for use in filter |

## Practical Examples

**Extract a field from JSON:**
```bash
echo '{"foo": 0}' | jq .
echo '{"foo": 0, "bar": 1}' | jq .foo
```

**Pretty-print and sort keys:**
```bash
echo '{"z": 1, "a": 2}' | jq -S .
```

**Compact JSON output:**
```bash
echo '{"foo": 0}' | jq -c .
```

**Extract and output raw strings (no quotes):**
```bash
echo '{"name": "Alice"}' | jq -r .name
```

**Process array data:**
```bash
echo '[1,2,3]' | jq -s 'add'
```

**Pass variables into filter:**
```bash
echo '{"value": 5}' | jq --arg name "test" '{name: $name, value: .value}'
```

## Important Notes

- The simplest filter is `.` which copies input to output with formatting
- For advanced filter syntax and operations, refer to the full jq manual
- Named arguments passed with `--arg` and `--argjson` are available as `$ARGS.named[]`
- Positional arguments passed with `--args` or `--jsonargs` are available as `$ARGS.positional[]`
- Use `--exit-status` to set exit code based on output (useful for conditionals in scripts)
