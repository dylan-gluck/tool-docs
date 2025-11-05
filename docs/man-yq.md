# yq - Command-line YAML/JSON processor

A lightweight and flexible command-line YAML/JSON processor. Query, filter, merge, and transform YAML and JSON documents using an intuitive expression syntax.

## Common Use Cases

- Extract specific values from YAML/JSON files
- Filter and transform structured data documents
- Merge multiple YAML/JSON files
- Update configuration files programmatically
- Convert between YAML and JSON formats
- Validate and reformat data structures

## Essential Flags

| Flag | Description |
|------|-------------|
| `-r, --raw-output` | Output raw strings without quotes |
| `-o, --output-format` | Specify output format (yaml, json, xml, csv, tsv, html) |
| `-i, --inplace` | Modify files in-place instead of printing to stdout |
| `-s, --slurp` | Read entire input into array before processing |
| `-n, --null-input` | Use null as input instead of reading from stdin/files |
| `-c, --compact-output` | Compact output format (no pretty-printing) |
| `--arg key value` | Set a variable accessible in expressions |
| `-M, --no-colors` | Disable colored output |
| `--indent` | Set indentation level for output (default: 2) |
| `-e, --exit-status` | Set exit code based on query result |

## Practical Examples

### Extract a single value
```bash
yq '.metadata.name' config.yaml
yq '.spec.replicas' deployment.json
```

### Extract with raw output (no quotes)
```bash
yq -r '.spec.image' pod.yaml
```

### Filter arrays
```bash
yq '.items[] | select(.status == "active")' data.yaml
```

### Update values in-place
```bash
yq -i '.spec.replicas = 3' deployment.yaml
```

### Convert YAML to JSON
```bash
yq -o json config.yaml
```

### Merge multiple files
```bash
yq eval-all 'select(fileIndex == 0) * select(fileIndex == 1)' file1.yaml file2.yaml
```

### Set a variable for use in expression
```bash
yq --arg replicas "5" '.spec.replicas = $replicas' deployment.yaml
```

## Important Notes

- **Expressions use dot notation**: Access nested fields with `.field.subfield`
- **Array indices**: Use `.[0]` for first element, `.[]` to iterate all elements
- **Pipe operator**: Chain operations with `|` to pass results through multiple filters
- **File input**: Read from files directly or via stdin
- **Comments are preserved**: YAML comments remain intact when using `-i` flag
- **Large files**: Use `-s` (slurp) cautiously with large inputs as it loads everything into memory
