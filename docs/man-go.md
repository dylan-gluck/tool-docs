# Go CLI - tldr Guide

**Go** is an open-source programming language for building fast, reliable, and efficient software. The `go` command compiles, tests, installs, and manages Go packages and modules.

## Common Use Cases

- Compile and run Go programs locally
- Build binaries for deployment
- Run automated tests and benchmarks
- Manage dependencies with Go modules
- Format and lint code for consistency
- Generate documentation and cross-compilation

## Essential Flags

- `go run [file.go]` - Compile and execute a single Go file or package
- `go build` - Compile a Go package into a binary executable
- `go install` - Compile and install a package to `$GOPATH/bin`
- `go test` - Run tests for the current package (files ending in `_test.go`)
- `go get [module]` - Download and install a module or package
- `go mod init [module-name]` - Initialize a new Go module
- `go mod tidy` - Clean up unused dependencies and add missing ones
- `go fmt` - Format Go code to follow standard conventions
- `go vet` - Analyze code for suspicious constructs and potential errors
- `-o [name]` - Specify output filename for build/compile operations

## Practical Examples

```bash
# Run a single Go file
go run main.go

# Build a binary executable
go build -o myapp

# Run all tests in current package
go test

# Run tests with verbose output
go test -v

# Download and install a package
go get github.com/user/repo

# Initialize a new module
go mod init myapp

# Clean up module dependencies
go mod tidy

# Format all Go files in project
go fmt ./...

# Check code for errors
go vet ./...
```

## Important Notes

- Go modules are the standard dependency management system; use `go.mod` files for version control
- Always run `go mod tidy` after adding or removing imports to keep dependencies clean
- Test files must follow the `_test.go` naming convention
- Cross-compilation is built-in: use `GOOS` and `GOARCH` environment variables
- The `go fmt` command modifies files in-place; no preview available
- Set `GO111MODULE=on` for older Go versions to enable module support (Go 1.13+ has modules enabled by default)
