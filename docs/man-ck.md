# ck - CloudKit Command-Line Tool

**One-line description**: A command-line interface for managing CloudKit containers, records, and data in Apple's CloudKit framework.

## Common Use Cases

- Manage CloudKit containers and databases from the terminal
- Create, read, update, and delete CloudKit records
- Query and filter CloudKit data
- Set up and configure CloudKit schemas
- Test CloudKit functionality during development

## Essential Flags

| Flag | Purpose |
|------|---------|
| `--container` | Specify the CloudKit container to use |
| `--database` | Select public, private, or shared database |
| `--zone` | Specify the CloudKit zone for operations |
| `--record-type` | Define or filter by record type |
| `--query` | Execute query operations on records |
| `--output` | Format output as JSON, table, or text |
| `--verbose` | Enable detailed logging and debug output |
| `--config` | Path to configuration file |

## Practical Examples

```bash
# Create a new record in CloudKit
ck record create --container MyContainer --record-type User --data '{"name":"John"}'

# Query records matching criteria
ck record query --container MyContainer --record-type User --filter 'age > 18'

# List all records in a zone
ck record list --container MyContainer --zone Default

# Update an existing record
ck record update --container MyContainer --record-id abc123 --data '{"status":"active"}'

# Delete a record
ck record delete --container MyContainer --record-id abc123

# Export database to JSON
ck export --container MyContainer --database public --output json
```

## Important Notes

- Requires valid CloudKit credentials and container setup
- The `--container` flag is typically required for most operations
- Use caution with delete operations as they may be irreversible
- JSON output format is useful for scripting and automation
- Check CloudKit dashboard for container and database details before executing commands

