# PostgreSQL tldr Guide

PostgreSQL is a powerful, open-source relational database system with extensive SQL support and advanced features for data integrity and scalability.

## Common Use Cases

- Connect to a database and execute queries
- Create and manage databases, tables, and users
- Perform data backups and restores
- Monitor database performance and connections
- Configure database parameters and settings

## Essential Commands

**psql** - Interactive PostgreSQL client
- `psql -U username -d database_name` - Connect to a database
- `psql -U username -h localhost -d database_name` - Connect with explicit host
- `psql -c "SQL_COMMAND"` - Execute a single SQL command

**createdb** - Create a new database
- `createdb database_name` - Create a database
- `createdb -O owner_username database_name` - Create database with specific owner

**dropdb** - Delete a database
- `dropdb database_name` - Remove a database (be careful!)

**createuser** - Create a database user/role
- `createuser username` - Create a new user
- `createuser -P username` - Create user and prompt for password

**dropuser** - Delete a database user
- `dropuser username` - Remove a user

**pg_dump** - Backup a database
- `pg_dump database_name > backup.sql` - Export database to SQL file
- `pg_dump -Fc database_name > backup.dump` - Binary format backup

**psql -f** - Restore from backup
- `psql -d database_name -f backup.sql` - Restore from SQL file

## Practical Examples

```bash
# Connect to default database
psql

# Connect to specific database as specific user
psql -U postgres -d mydb

# Execute a query and exit
psql -U postgres -d mydb -c "SELECT * FROM users;"

# Create a new database
createdb -U postgres myapp_db

# Create a user with password
createuser -U postgres -P john_doe

# Backup entire database
pg_dump -U postgres mydb > mydb_backup.sql

# Restore from backup
psql -U postgres -d mydb -f mydb_backup.sql

# List all databases (inside psql)
\l

# List all tables (inside psql)
\dt

# Describe table structure (inside psql)
\d table_name
```

## Important Notes

- PostgreSQL typically runs on port 5432 (use `-p` flag to change)
- Default superuser is usually `postgres`
- Always backup important databases before making changes
- User passwords are not stored in command history; use `-W` flag to prompt securely
- Connection strings use format: `postgresql://user:password@host:port/database`
- Use `\q` to exit the psql interactive prompt
- Most commands require appropriate user permissions to execute

## psql Meta-Commands (Inside Interactive Shell)

- `\l` - List all databases
- `\c database_name` - Connect to a database
- `\dt` - List all tables
- `\d table_name` - Describe table structure
- `\du` - List all users/roles
- `\q` - Quit psql
