# fish - The Friendly Interactive Shell

A command-line shell written for interactive use with auto-suggestions, syntax highlighting, and modern scripting features.

## Common Use Cases

- Start an interactive fish shell session
- Execute fish scripts from files
- Run commands directly with `-c` flag
- Configure shell startup with init commands
- Debug and profile shell performance
- Enable private mode for sensitive sessions

## Essential Flags

| Flag | Description |
|------|-------------|
| `-c, --command=COMMAND` | Execute specified commands instead of reading from commandline; additional args become `$argv` |
| `-C, --init-command=COMMANDS` | Evaluate commands after config loads but before `-c` or interactive input |
| `-i, --interactive` | Force the shell to be interactive |
| `-l, --login` | Act as if invoked as a login shell |
| `-N, --no-config` | Do not read configuration files |
| `-n, --no-execute` | Perform syntax checking without executing commands |
| `-P, --private` | Enable private mode - no history access or storage |
| `-p, --profile=FILE` | Output timing information for executed commands to specified file |
| `-d, --debug=CATEGORIES` | Enable debug output with pattern matching for categories |
| `-v, --version` | Print version and exit |

## Practical Examples

Start a fish shell session:
```bash
fish
```

Execute a script:
```bash
fish /path/to/script.fish
```

Run commands directly:
```bash
fish -c 'echo Hi there!'
```

Pass arguments to commands:
```bash
fish -c 'printf %s\n $argv' "first line" "second line"
```

Load a config file before running a script:
```bash
fish --init-command "source otherfile" script.fish
```

Profile startup performance:
```bash
fish --profile-startup /tmp/start.prof -ic exit
sort -nk2 /tmp/start.prof
```

Check syntax without executing:
```bash
fish -n script.fish
```

## Important Notes

- Exit status is the status of the last foreground command executed
- Full manual available with `help` command inside fish or via `fish-doc(1)` man page
- Tutorial available via `help tutorial` or `man fish-tutorial`
- Debug output goes to stderr by default; redirect with `--debug-output`
- Feature flags can be enabled with `-f, --features=FLAGS` (comma-separated)
