# air - Live reload for Go applications

Live reload utility for Go development that automatically restarts your application when source files change.

## Common Use Cases

- Auto-restart Go applications during development without manual recompilation
- Watch specific directories and rebuild on file changes
- Run tests automatically when code changes
- Develop web servers and APIs with instant feedback
- Manage multiple build configurations for different environments

## Essential Flags

- `-c, --config` - Specify a custom configuration file (default: `.air.toml`)
- `-d, --debug` - Enable debug output with verbose logging
- `-v, --version` - Display the current air version
- `--root` - Set the root directory to watch for changes
- `-t, --test` - Run tests instead of building the application
- `run` - Start watching and reloading the application

## Practical Examples

**Basic usage - watch current directory:**
```bash
air
```

**Use custom config file:**
```bash
air -c .air.custom.toml
```

**Enable debug mode for troubleshooting:**
```bash
air -d
```

**Run tests automatically on file changes:**
```bash
air -t
```

**Set a specific root directory to watch:**
```bash
air --root ./src
```

**Check installed version:**
```bash
air -v
```

## Important Notes

- air requires Go to be installed on your system
- Configuration is typically managed via `.air.toml` file in your project root
- air watches Go files and rebuilds when changes are detected
- The tool works best with standard Go project structures
- By default, air builds and runs your binary in the current working directory

## Configuration Basics

Create an `.air.toml` file in your project root:
```toml
root = "."
testdata_dir = "testdata"
tmp_dir = "tmp"

[build]
  cmd = "go build -o ./tmp/main ."
  bin = "tmp/main"
  full_bin = ""
  include_ext = ["go", "tpl", "tmpl", "html"]
  include_dir = [""]
  exclude_dir = ["assets", "tmp", "vendor", "testdata"]
```
