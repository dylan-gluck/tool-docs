# air

Live reload utility for Go applications that automatically rebuilds and restarts your binary when source files change.

## Common Use Cases

- **Develop Go projects** with instant feedback on code changes
- **Auto-rebuild and rerun** your application during development
- **Monitor file changes** in your project directory
- **Run pre/post build hooks** for custom development workflows
- **Customize build behavior** with configuration flags

## Essential Flags

- `-c string` - Specify config file path (default uses `.air.toml`)
- `-build.cmd string` - Shell command to build binary (default: `"go build -o ./tmp/main ."`)
- `-build.bin string` - Output binary path (default: `"./tmp/main"`)
- `-build.include_ext string` - File extensions to watch (default: `"go,tpl,tmpl,html"`)
- `-build.exclude_dir string` - Directories to ignore (default: `"assets,tmp,vendor,testdata"`)
- `-build.exclude_regex string` - Exclude files matching regex (default: `"_test.go"`)
- `-build.pre_cmd string` - Commands to run before each build
- `-build.post_cmd string` - Commands to run after termination
- `-build.rerun string` - Rerun binary after build (default: `"false"`)
- `-tmp_dir string` - Temporary directory for build artifacts (default: `"tmp"`)
- `-d` - Enable debug mode
- `-v` - Show version

## Practical Examples

```bash
# Start air with default configuration
air

# Initialize a new .air.toml config file
air init

# Use a custom config file
air -c .air.prod.toml

# Enable debug mode
air -d

# Watch only specific file extensions
air -build.include_ext go,tmpl

# Exclude additional directories from watching
air -build.exclude_dir node_modules,build,dist

# Run custom build command
air -build.cmd "make build"

# Customize binary output path
air -build.bin ./build/app
```

## Important Notes

- Air requires a working directory and creates a `tmp/` directory by default for temporary files
- The default build command uses `go build`; modify with `-build.cmd` if using make or other build tools
- File watching is not recursive by default; use `-build.include_dir` to specify watched directories
- Windows does not support the interrupt signal feature (`-build.send_interrupt`)
- Create a `.air.toml` config file for persistent settings across sessions using `air init`
