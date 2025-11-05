# Elixir CLI - tldr Guide

## Overview
Elixir is a dynamic, functional language built on the Erlang VM. The `elixir` command runs Elixir code, scripts, and interactive sessions.

## Common Use Cases
- Running Elixir scripts and one-liners
- Starting an interactive Elixir shell (IEx)
- Evaluating Elixir expressions from the command line
- Executing code with custom options and environment settings
- Parallel compilation and execution with multiple cores

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-e` | Execute the given expression |
| `-r` | Require a file before running (preload) |
| `-S` | Execute a script in the Elixir load path |
| `--werl` | Use werl (Windows shell) |
| `--no-halt` | Don't halt the VM after execution |
| `-pa` | Add directory to Erlang code path |
| `-pz` | Add directory to end of Erlang code path |
| `--erl` | Pass options to the Erlang VM |
| `--sname` | Set short node name for clustering |
| `--name` | Set full node name for clustering |

## Practical Examples

```bash
# Start interactive Elixir shell
elixir

# Execute a single expression
elixir -e "IO.puts('Hello from Elixir')"

# Run an Elixir script file
elixir script.exs

# Require a file then run interactive shell
elixir -r config.exs

# Execute code with multiple files preloaded
elixir -r lib/module1.exs -r lib/module2.exs -e "MyModule.run()"

# Execute script in load path (must be in Elixir path)
elixir -S my_script.exs

# Start a named node for clustering
elixir --sname mynode --no-halt -e "Node.start()"

# Pass options to Erlang VM
elixir --erl "+K true" script.exs

# Run script without halting the VM
elixir --no-halt -e "Agent.start_link(fn -> :ok end)"
```

## Important Notes

- **Interactive vs Script**: Running `elixir` alone launches IEx (interactive shell). Provide a filename to execute a script.
- **File Extension**: Script files typically use `.exs` extension; `.ex` is for compiled modules.
- **Load Path**: Use `elixir -S` to execute scripts from directories in your Elixir load path.
- **Cluster Mode**: Use `--sname` (local) or `--name` (distributed) for multi-node setups.
- **Halt Behavior**: Scripts halt the VM by default; use `--no-halt` to keep it running.
- **Erlang Integration**: Pass Erlang options with `--erl` (e.g., `"+K true"` enables kernel polling).

## Installation & Requirements

Requires Erlang/OTP to be installed. Install Elixir via:
- **macOS**: `brew install elixir`
- **Ubuntu**: `apt-get install elixir`
- **Manual**: Download from https://elixir-lang.org/install.html
