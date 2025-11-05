# rebar3

Rebar3 is a tool for working with Erlang projects. It provides build, dependency management, testing, and release functionality for Erlang applications.

## Common Use Cases

- **Compiling Erlang code**: Build applications and dependencies from source
- **Managing dependencies**: Fetch, list, and upgrade project dependencies
- **Running tests**: Execute EUnit and Common Test suites
- **Building releases**: Create production releases with embedded runtime
- **Static analysis**: Run Dialyzer for type checking and cross-reference analysis
- **Generating documentation**: Create API docs using edoc

## Essential Tasks

| Task | Description |
|------|-------------|
| `compile` | Compile apps .app.src and .erl files |
| `get-deps` | Fetch dependencies |
| `deps` | List dependencies (asterisk marks mismatches with config) |
| `upgrade` | Upgrade dependencies to latest versions |
| `release` | Build a release of the project |
| `eunit` | Run EUnit tests |
| `ct` | Run Common Tests |
| `dialyzer` | Run Dialyzer analyzer for type checking |
| `shell` | Run interactive shell with project apps and deps loaded |
| `tree` | Print dependency tree |

## Key Flags

- `-h, --help`: Print help information
- `-v, --version`: Show version information
- `-d, --deps_only` (compile): Compile only dependencies, not project apps
- `DEBUG=1`: Set environment variable for detailed output
- `-d, --dev-mode` (release): Symlink apps and config instead of copying
- `-n, --relname` (release): Specify release name
- `-v, --relvsn` (release): Specify release version

## Practical Examples

```bash
# Check rebar3 version
rebar3 version

# Fetch and compile all dependencies
rebar3 get-deps
rebar3 compile

# List project dependencies
rebar3 deps

# Run unit tests
rebar3 eunit

# Run Common Tests
rebar3 ct

# Build a production release
rebar3 release

# Run Erlang shell with project loaded
rebar3 shell

# Display dependency tree
rebar3 tree

# Get detailed help on a task
rebar3 help <TASK>

# Enable detailed output
DEBUG=1 rebar3 compile
```

## Important Notes

- Use `rebar3 help <TASK>` to get detailed help for any specific task or subtask
- Run `rebar3 completion` to generate shell completion files
- The `as` and `do` tasks allow running multiple tasks in sequence
- Experimental tasks (`manifest`, `vendor`) and local tasks (`install`, `upgrade`) are available under subcommands
- Dependencies marked with an asterisk (*) in `rebar3 deps` don't match the config file
