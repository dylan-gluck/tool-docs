# go - Tool for Managing Go Source Code

Go is a toolchain for compiling, testing, and managing Go source code and dependencies. It provides commands for building packages, running tests, managing modules, and more.

## Common Use Cases

- **Build and compile** Go programs and packages
- **Run programs** directly without compilation to disk
- **Test** packages and check for mistakes with `vet`
- **Format and fix** code to use new APIs
- **Manage dependencies** and modules for your project
- **View documentation** for packages and symbols

## Essential Commands

| Command | Purpose |
|---------|---------|
| `go build` | Compile packages and dependencies into executable |
| `go run` | Compile and run Go program in one step |
| `go test` | Test packages and execute test functions |
| `go get` | Add/update dependencies and install them |
| `go install` | Compile and install packages and dependencies |
| `go fmt` | Reformat package source files (via gofmt) |
| `go vet` | Report likely mistakes in packages |
| `go mod` | Module maintenance (init, tidy, download, etc.) |
| `go doc` | Show documentation for packages or symbols |
| `go list` | List packages or modules |
| `go version` | Print Go version information |

## Practical Examples

```bash
# Compile a Go program
go build main.go

# Compile and run a program immediately
go run main.go

# Run tests in the current package
go test

# Run tests with verbose output
go test -v

# Add a dependency to your project
go get github.com/some/package

# Remove unused dependencies and tidy go.mod
go mod tidy

# View documentation for a package
go doc fmt

# Format all Go files in the current directory
go fmt ./...

# Check for mistakes in packages
go vet ./...
```

## Important Notes

- Use `go help <command>` for detailed information about any command
- Use `go help <topic>` for advanced topics (modules, build constraints, environment variables, etc.)
- Commands can accept flags and arguments passed after the command name
- The Go toolchain manages dependencies through `go.mod` and `go.sum` files in module mode
- Exit code 2 indicates help was displayed rather than an error

## Common Help Topics

Access detailed information with `go help <topic>`:
- `buildconstraint` - Build constraints syntax
- `modules` - Module system and versioning
- `packages` - Package lists and patterns
- `environment` - Environment variables (GOPATH, GOPROXY, etc.)
- `c` - Calling between Go and C code
- `vcs` - Version control configuration
