# lazysql

A lazy SQL database browser with an interactive terminal UI.

## Common Use Cases

- Connect to a database and browse tables interactively using a terminal UI
- Start in picker mode to select from saved database connections
- Debug and explore SQL databases without writing complex queries
- View database schemas and data in a user-friendly interface

## Essential Flags

- `-config string`: Specify a custom config file (default: `~/.config/lazysql/config.toml` or equivalent)
- `-logfile string`: Write logs to a specific file for debugging
- `-loglevel string`: Set logging verbosity level (default: `info`)
- `-version`: Display the installed version of lazysql

## Practical Examples

Connect directly to a database:
```bash
lazysql "postgres://user:password@localhost/dbname"
```

Start in picker mode (no connection URL provided):
```bash
lazysql
```

Connect with a custom config file:
```bash
lazysql -config ~/.lazysql/custom.toml "mysql://user:password@localhost/dbname"
```

Enable debug logging:
```bash
lazysql -loglevel debug -logfile ~/lazysql.log "sqlite:///path/to/database.db"
```

Check the installed version:
```bash
lazysql -version
```

## Important Notes

- If no `connection_url` is provided, lazysql starts in picker mode allowing you to select from saved connections
- Configuration files use TOML format
- Supports multiple database backends (PostgreSQL, MySQL, SQLite, etc.) via standard database URLs
- Logs are written to the specified file when `-logfile` is set alongside appropriate log level
