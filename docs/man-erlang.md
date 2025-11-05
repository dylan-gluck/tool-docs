# erlang tldr - Start the Erlang Runtime System

Start an Erlang runtime system with configurable behavior through emulator flags, init flags, and plain arguments.

## Common Use Cases

- Start an interactive Erlang shell for development and testing
- Run Erlang applications with specific configuration parameters
- Create distributed Erlang nodes for clustering and communication
- Execute Erlang code non-interactively with custom initialization
- Configure system resources and performance tuning parameters

## Essential Flags

**Distribution & Networking:**
- `-sname Name` - Create a distributed node with short name (local network only)
- `-name Name` - Create a distributed node with fully qualified name (long form)
- `-setcookie Cookie` - Set the magic cookie for secure node communication
- `-proto_dist inet_tls` - Use TLS/SSL for distribution (security recommended)

**Execution Control:**
- `-noshell` - Start without an interactive shell
- `-noinput` - Prevent reading input from stdin
- `-s Mod [Func [Args]]` - Call function after boot (arguments as atoms)
- `-eval Expr` - Evaluate an Erlang expression during startup
- `-run Mod [Func [Args]]` - Call function (arguments as strings, more flexible)

**Performance Tuning:**
- `+S Schedulers:Online` - Set number of scheduler threads to create and online
- `+P MaxProcesses` - Set maximum number of processes (default: 1,048,576)
- `+Q MaxPorts` - Set maximum number of ports (default: 65,536)
- `+hms Size` - Set default heap size for processes

**Configuration:**
- `-config File.config` - Load configuration file for applications
- `-boot File.boot` - Specify boot file for system startup
- `-pa Dir` - Prepend directory to code search path
- `-pz Dir` - Append directory to code search path

## Practical Examples

```bash
# Basic interactive shell
erl

# Create a distributed node
erl -sname mynode -setcookie secret

# Run a module function at startup
erl -s my_app start -noshell

# Evaluate Erlang code and exit
erl -eval 'io:format("Hello~n"), erlang:halt()' -noshell

# Start with configuration file
erl -config /etc/app.config -boot /opt/app/start

# Distributed node with TLS (secure)
erl -name node1@example.com -proto_dist inet_tls -setcookie mysecret

# High-performance configuration
erl +S 8:8 +P 2000000 -s myapp start -noinput
```

## Important Notes

- **Security Warning**: Never use distributed nodes without `-proto_dist inet_tls` in production
- Arguments starting with `+` are emulator flags, `-` are init flags
- Use `-extra` to pass plain arguments to your application
- Set `ERL_CRASH_DUMP` environment variable to control crash dump location
- The `.erlang` startup file in home directory is automatically loaded
- For production: use `-detached` flag to run as background process
- Node names must be unique in a distributed cluster

