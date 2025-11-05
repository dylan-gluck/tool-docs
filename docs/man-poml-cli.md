# poml-cli - TOML/YAML Configuration Tool

A command-line utility for reading, writing, and manipulating TOML and YAML configuration files. Useful for programmatically managing configuration data without manual file editing.

## Common Use Cases

- Extract values from TOML/YAML config files
- Update configuration values from the command line
- Convert between TOML and YAML formats
- Validate configuration file structure
- Merge multiple configuration files
- Query nested configuration values

## Essential Flags

| Flag | Purpose |
|------|---------|
| `get <key>` | Retrieve a value by key path (e.g., `poml-cli get database.host`) |
| `set <key> <value>` | Set a configuration value (e.g., `poml-cli set port 8080`) |
| `delete <key>` | Remove a key from the configuration |
| `-f, --file <path>` | Specify the configuration file to read/write |
| `-o, --output <path>` | Write results to a specific output file |
| `--format <format>` | Specify output format (toml, yaml, json) |
| `validate` | Check if configuration file is valid |
| `merge <file>` | Merge another configuration file into the current one |

## Practical Examples

**Read a value from config.toml:**
```bash
poml-cli -f config.toml get server.port
```

**Update a configuration value:**
```bash
poml-cli -f config.toml set database.host localhost
```

**Convert TOML to YAML:**
```bash
poml-cli -f config.toml --format yaml -o config.yaml
```

**Validate a configuration file:**
```bash
poml-cli -f config.toml validate
```

**Delete a configuration key:**
```bash
poml-cli -f config.toml delete old_setting
```

**Merge configuration files:**
```bash
poml-cli -f base.toml merge overrides.toml -o merged.toml
```

## Important Notes

- Always specify the file path with `-f` to avoid modifying unintended files
- Nested keys use dot notation (e.g., `section.subsection.key`)
- Back up configuration files before using `set` or `delete` commands
- Use `validate` before applying changes to critical configurations
- Output format defaults to the same format as input unless specified
