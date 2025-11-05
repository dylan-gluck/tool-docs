# PostgreSQL Server (postgres)

PostgreSQL server - the core database engine that manages data storage, query processing, and client connections.

## Common Use Cases

- **Start the database server** with a specified data directory
- **Listen on specific ports and hostnames** for client connections
- **Configure runtime parameters** for performance tuning
- **Enable SSL/TLS connections** for secure communication
- **Run in single-user mode** for maintenance or recovery tasks

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-D DATADIR` | Specify the database directory (cluster data location) |
| `-p PORT` | Set the port number to listen on (default: 5432) |
| `-h HOSTNAME` | Set the host name or IP address to listen on |
| `-l` | Enable SSL connections for encrypted communication |
| `-c NAME=VALUE` | Set a run-time parameter (can be used multiple times) |
| `-i` | Enable TCP/IP connections (legacy option) |
| `-B NBUFFERS` | Set the number of shared buffers |
| `-k DIRECTORY` | Specify Unix-domain socket location |
| `-N MAX-CONNECT` | Set maximum number of allowed connections |
| `--describe-config` | Print all configuration parameters and exit |

## Practical Examples

```bash
# Start PostgreSQL server with specific data directory
postgres -D /var/lib/postgresql/data

# Start server on custom port with hostname binding
postgres -D /var/lib/postgresql/data -p 5433 -h localhost

# Enable SSL connections
postgres -D /var/lib/postgresql/data -l

# Set runtime parameters at startup
postgres -D /var/lib/postgresql/data -c shared_buffers=256MB -c work_mem=16MB

# Start in single-user mode for maintenance
postgres --single -D /var/lib/postgresql/data mydb

# Show all available configuration parameters
postgres --describe-config
```

## Important Notes

- The `-D` flag specifying the data directory is typically required for normal operation
- The `--single` flag must be the first argument if using single-user mode
- The `--boot` flag is reserved for bootstrapping mode (internal use)
- For complete runtime configuration settings documentation, refer to the PostgreSQL documentation
- Report bugs to: pgsql-bugs@lists.postgresql.org
- Official PostgreSQL home page: https://www.postgresql.org/
