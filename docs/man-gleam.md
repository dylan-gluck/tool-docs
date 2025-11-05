# Gleam - A statically typed language for the Erlang VM

Gleam is a programming language designed for building concurrent, fault-tolerant applications on the Erlang/OTP platform with compile-time type safety.

## Common Use Cases

- Creating strongly-typed backend services and microservices
- Building concurrent applications leveraging Erlang/OTP reliability
- Developing full-stack applications (Gleam compiles to both Erlang and JavaScript)
- Writing distributed systems with guaranteed type safety
- Building REST APIs and web applications with Gleam frameworks

## Essential Commands

- `gleam new <project>` - Create a new Gleam project
- `gleam add <package>` - Add a package dependency to your project
- `gleam build` - Compile your Gleam code
- `gleam run` - Build and run your Gleam application
- `gleam test` - Run your project's tests
- `gleam format` - Auto-format your Gleam code
- `gleam check` - Type-check code without building
- `gleam docs` - Generate HTML documentation for your project
- `gleam publish` - Publish a package to the Gleam package repository

## Practical Examples

```bash
# Create a new Gleam project
gleam new my_project
cd my_project

# Add a dependency (e.g., a HTTP library)
gleam add wisp

# Type-check your code
gleam check

# Build your project
gleam build

# Run tests
gleam test

# Format all code in your project
gleam format

# Generate and view documentation
gleam docs

# Run your application
gleam run
```

## Important Notes

- **Type Safety**: All types are checked at compile time; runtime type errors are virtually eliminated
- **Package Management**: Gleam uses a central package repository; check [packages.gleam.run](https://packages.gleam.run) for available libraries
- **Multi-Target Compilation**: Gleam can compile to Erlang (server-side) or JavaScript (browser/Node.js)
- **Erlang/OTP Knowledge**: Understanding Erlang/OTP concepts helps when working with Gleam's concurrency features
- **Community Resources**: The official book and interactive tour are at [gleam.run](https://gleam.run)
