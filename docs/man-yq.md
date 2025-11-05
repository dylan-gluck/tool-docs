# yq

A portable command-line YAML/JSON/XML data file processor for querying and transforming structured data.

## Common Use Cases

- **Query nested data**: Extract specific fields from YAML/JSON files using path expressions
- **Transform between formats**: Convert between YAML, JSON, XML, CSV, TOML, and other formats
- **Update files in place**: Modify YAML/JSON files directly without creating backups
- **Process multiple documents**: Handle YAML files with multiple documents (separated by `---`)
- **Create data from scratch**: Generate new YAML/JSON structures without reading input

## Essential Flags

| Flag | Description |
|------|-------------|
| `-i, --inplace` | Update the file in place instead of printing to stdout |
| `-p, --input-format` | Specify input format: `auto`, `yaml`, `json`, `xml`, `csv`, `tsv`, `toml`, `ini` |
| `-o, --output-format` | Specify output format (same options as input-format) |
| `-r, --unwrapScalar` | Print scalar values without quotes or colors (default for YAML) |
| `-P, --prettyPrint` | Pretty print output (shorthand for style = "") |
| `-n, --null-input` | Evaluate expression without reading input (useful for creating docs) |
| `-s, --split-exp` | Write each result to separate files using expression pattern |
| `-I, --indent` | Set output indentation level (default 2) |
| `-e, --exit-status` | Set exit status if matches are null, false, or not found |
| `-f, --from-file` | Load expression from a file instead of command line |

## Practical Examples

```bash
# Query a field from YAML
yq '.stuff' myfile.yml

# Update a field in place
yq -i '.stuff = "foo"' myfile.yml

# Convert JSON to YAML with pretty printing
yq -P -o yaml sample.json

# Parse and process XML with auto-detection
cat file.xml | yq -p xml

# Extract multiple fields and output as JSON
yq -o json '.field1, .field2' data.yaml

# Create a new YAML document from scratch
yq -n '.name = "John" | .age = 30'

# Process all YAML documents in a file at once
yq eval-all '.metadata.version' multi-doc.yaml
```

## Important Notes

- yq auto-detects file format by extension; use `-p` flag to override
- Expressions use path notation like `.field`, `.array[0]`, `.nested.value`
- The default command is `eval`; use `eval-all` to process all documents together
- Multiple expressions separated by commas can extract multiple values at once
- Use `--null-input` with `-n` to generate data without reading files

