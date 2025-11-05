# crawl4ai-migrate

Migrate Crawl4AI database to file-based storage.

## Common Use Cases

- Migrate from existing database to file-based storage system
- Use default database location during migration
- Specify custom database path for migration operations
- Convert legacy database configurations to new file-based format

## Essential Flags

| Flag | Description |
|------|-------------|
| `-h, --help` | Show help message and exit |
| `--db-path DB_PATH` | Custom database path for migration source |

## Practical Examples

**Run migration with default database location**:
```bash
crawl4ai-migrate
```

**Migrate from a custom database path**:
```bash
crawl4ai-migrate --db-path /path/to/custom/database
```

**Display help information**:
```bash
crawl4ai-migrate --help
```

## Important Notes

- The tool migrates Crawl4AI databases to file-based storage format
- If no custom database path is specified, the migration uses the default database location
- Ensure proper file permissions and disk space before running migration
