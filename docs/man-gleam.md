# gleam

**Gleam 1.13.0** - A statically typed language that compiles to JavaScript and Erlang.

## Common Use Cases

- Build and check Gleam projects with type safety
- Manage project dependencies via Hex package manager
- Format and fix code automatically
- Run tests and development servers
- Generate HTML documentation from code
- Publish packages to Hex registry

## Essential Commands

| Command | Purpose |
|---------|---------|
| `build` | Compile the project to JavaScript and/or Erlang |
| `check` | Type check the project without generating artifacts |
| `test` | Run the project test suite |
| `run` | Execute the project entrypoint |
| `dev` | Run the project development entrypoint |
| `format` | Format source code according to standard conventions |
| `add` | Add new dependencies to the project |
| `remove` | Remove dependencies from the project |
| `docs` | Render HTML documentation from source code |
| `new` | Create a new Gleam project |
| `publish` | Publish the project to the Hex package manager |
| `clean` | Remove all build artifacts |

## Practical Examples

```bash
# Create a new Gleam project
gleam new my_project

# Type check the project
gleam check

# Build the project
gleam build

# Format source code
gleam format

# Run tests
gleam test

# Run the development entrypoint
gleam dev

# Add a dependency
gleam add my_package

# Remove a dependency
gleam remove my_package

# Publish to Hex
gleam publish

# Display version
gleam --version
```

## Important Notes

- Gleam is a statically typed language designed for both JavaScript and Erlang backends
- The `check` command validates types without generating output files
- Use `format` to maintain consistent code style across the project
- Dependencies are managed through the Hex package manager using `add`, `remove`, and `update` commands
- The `dev` command is specifically for running development entrypoints
- Use `help` with any subcommand for more detailed information: `gleam <COMMAND> --help`
