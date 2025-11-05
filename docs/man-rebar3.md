# rebar3 - Erlang Build Tool

A comprehensive build automation tool for Erlang/OTP projects. rebar3 handles dependency management, compilation, testing, and release building with a focus on convention over configuration.

## Common Use Cases

- Build and compile Erlang/OTP projects
- Manage project dependencies automatically
- Run unit tests and eunit test suites
- Create release packages and deployments
- Generate documentation and code analysis reports
- Manage multiple profiles (dev, prod, test)

## Essential Commands

- `rebar3 new` - Create a new Erlang project from templates
- `rebar3 compile` - Compile project source code and dependencies
- `rebar3 clean` - Remove build artifacts and compiled files
- `rebar3 test` - Run all test suites (eunit, ct, etc.)
- `rebar3 dialyzer` - Run static type analysis tool
- `rebar3 release` - Build a release for deployment
- `rebar3 eunit` - Run eunit tests specifically
- `rebar3 ct` - Run common test suite
- `rebar3 shell` - Start an interactive Erlang shell with project loaded
- `rebar3 as <profile> <command>` - Run command with specific profile

## Important Flags & Options

- `-v, --verbose` - Enable verbose output for debugging
- `--force` - Force overwrite existing files or skip confirmations
- `--profile <name>` - Specify build profile (dev, prod, test, etc.)
- `-c, --config <file>` - Specify custom rebar.config file path
- `-r, --recursive` - Recursively apply commands to all subprojects
- `--all-deps` - Include all dependencies in operations
- `--no-deps` - Skip dependency resolution
- `--skip-deps` - Don't build dependencies, assume available
- `-j, --jobs <n>` - Parallel job count for compilation

## Practical Examples

**Create a new OTP application:**
```bash
rebar3 new app myapp
```

**Compile the project with all dependencies:**
```bash
rebar3 compile
```

**Run all tests:**
```bash
rebar3 test
```

**Build production release:**
```bash
rebar3 as prod release
```

**Run dialyzer for type checking:**
```bash
rebar3 dialyzer
```

**Start interactive shell with project loaded:**
```bash
rebar3 shell
```

**Run tests with verbose output:**
```bash
rebar3 -v test
```

## Important Notes

- rebar3 uses `rebar.config` file for project configuration (similar to package.json)
- Dependencies are stored in `_build/` directory, not checked into version control
- Profiles (dev, prod, test) allow different configurations per environment
- The `.app.src` file defines application metadata and dependencies
- Always run `rebar3 clean` before switching between major configuration changes
- Common test (ct) requires test files in `test/` directory
- Release builds require OTP application structure with proper `.app` files
