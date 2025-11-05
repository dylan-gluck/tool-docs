# Elixir

Elixir is a dynamic, functional programming language built on the Erlang VM, designed for building scalable and maintainable applications.

## Common Use Cases

- Execute Elixir scripts directly with `elixir script.exs`
- Evaluate inline Elixir code with `-e` or `--eval`
- Require and load files before execution with `-r`
- Run scripts from PATH with `-S`
- Build distributed nodes for clustering and message passing
- Configure Erlang VM runtime behavior

## Essential Flags

| Flag | Description |
|------|-------------|
| `-e "COMMAND"` | Evaluates the given command (can be used multiple times) |
| `-r "FILE"` | Requires the given files/patterns before execution (repeatable) |
| `-pr "FILE"` | Requires files/patterns in parallel (repeatable) |
| `-S SCRIPT` | Finds and executes the given script in $PATH |
| `-v, --version` | Prints Erlang/OTP and Elixir versions |
| `--help, -h` | Prints help message |
| `--color, --no-color` | Enables or disables ANSI coloring |
| `--erl "SWITCHES"` | Passes switches down to the Erlang runtime |
| `--no-halt` | Does not halt the Erlang VM after execution |
| `--name NAME` | Makes and assigns a name to the distributed node |

## Practical Examples

```bash
# Run a script file
elixir script.exs

# Evaluate inline code
elixir -e "IO.puts('Hello, Elixir!')"

# Require a file then evaluate code
elixir -r lib/helpers.exs -e "Helper.greet()"

# Run a script from PATH
elixir -S escript_name

# Create a named distributed node
elixir --name mynode@localhost script.exs

# Pass Erlang options to the runtime
elixir --erl "+K true" script.exs

# Execute without halting the VM
elixir --no-halt script.exs
```

## Important Notes

- Standalone options (`-h`, `-v`, `--version`, `--short-version`) cannot be combined with other options
- Multiple repeatable options (marked with `*`) can be used: `-e`, `-r`, `-pr`, `-pa`, `-pz`, `--boot-var`, `--rpc-eval`
- Arguments passed after the `.exs` file or after `--` are passed to the executed code
- Use `$ELIXIR_ERL_OPTIONS` environment variable or `--erl` flag to configure Erlang runtime behavior
- Distribution options require Erlang networking support
- For releases, use `--boot`, `--vm-args`, and `--erl-config` to customize startup behavior
