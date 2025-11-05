# lazysql

A lazy (terminal UI) interface for SQL databases. Browse and query SQL databases with a keyboard-driven TUI (text user interface) instead of typing SQL commands.

## Common Use Cases

- **Interactive database exploration**: Browse tables, schemas, and data without writing SQL
- **Quick data queries**: Rapidly filter and view data with keyboard shortcuts
- **Database inspection**: View table structure and relationships visually
- **Ad-hoc data analysis**: Run queries and see results in a formatted table UI
- **Development workflow**: Quickly inspect database state during development

## Essential Flags

`--url` - Database connection URL or connection string (required for startup)

`--port` - Port number to connect to the database (default depends on database type)

`--host` - Host address for the database server (default: localhost)

`--user` - Username for database authentication (default: varies by database)

`--password` - Password for database authentication (will prompt if not provided)

`--db` / `--database` - Specific database name to connect to

`--driver` - Database driver type (postgres, mysql, sqlite, etc.)

`--help` - Show help message with all available options

`--version` - Display lazysql version information

## Practical Examples

```bash
# Connect to PostgreSQL database
lazysql --host localhost --port 5432 --user postgres --db myapp

# Use a connection URL
lazysql --url "postgres://user:password@localhost:5432/myapp"

# Connect to MySQL database
lazysql --host 192.168.1.100 --user admin --db production

# Connect to SQLite file
lazysql --driver sqlite --url "/path/to/database.db"

# Connect with password prompt (more secure)
lazysql --host localhost --user postgres --db myapp

# Connect to remote database
lazysql --url "postgres://user:pass@db.example.com:5432/dbname"

# View version and exit
lazysql --version
```

## Important Notes

- **Interactive navigation**: Use arrow keys to browse tables, Tab to switch between panels, Enter to select items
- **Password security**: Avoid passing passwords in command line; lazysql will prompt for them
- **Connection strings**: Some databases prefer URL-style connections; check your database documentation for correct format
- **Read-only by default**: Verify your user permissions before expecting to modify data
- **Keyboard shortcuts**: Press `?` in the UI to view available keyboard commands and shortcuts
- **Database support**: Supports PostgreSQL, MySQL, SQLite, and other SQL databases depending on driver availability

