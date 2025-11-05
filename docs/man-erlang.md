# Erlang (erl) - Start the Erlang Runtime System

Start an Erlang runtime system with optional distributed networking, configuration, and initialization options.

## Common Use Cases

- **Start an interactive Erlang shell** for development and testing
- **Run Erlang applications with distributed nodes** for clustering and messaging
- **Execute Erlang code non-interactively** with `-noshell` and `-eval`
- **Configure applications** using boot files and configuration files
- **Start a remote shell** connected to another running Erlang node

## Essential Flags

**Distribution & Networking:**
- `-name Node@Host` - Start as a fully qualified distributed node
- `-sname NodeName` - Start as a short-name distributed node (no FQDN)
- `-setcookie Cookie` - Set magic cookie for node authentication
- `-hidden` - Start as a hidden node (not visible to other nodes)
- `-proto_dist inet_tls` - Use TLS/SSL for secure distribution (default is TCP)

**Startup & Initialization:**
- `-eval Expr` - Evaluate an Erlang expression and continue
- `-s Mod [Func [Args]]` - Call function at startup (arguments as atoms)
- `-S Mod [Func [Args]]` - Call function at startup (arguments as strings), implies `-noshell`
- `-run Mod [Func [Args]]` - Call function at startup (flexible arity)
- `-boot File` - Specify boot file for system initialization (default: `start.boot`)

**Input/Output Control:**
- `-noshell` - Start without interactive shell
- `-noinput` - No shell and never try to read input
- `-detached` - Detach from console (useful for daemons)
- `-async_shell_start` - Start shell in parallel with boot procedure

**Code & Configuration:**
- `-config Config` - Load application configuration file(s)
- `-pa Dir1 Dir2 ...` - Add directories to front of code path
- `-pz Dir1 Dir2 ...` - Add directories to end of code path
- `-mode interactive|embedded` - Auto-load modules (interactive) or require preloading (embedded)

## Practical Examples

**Start an interactive shell:**
```bash
erl
```

**Start a distributed node with a short name:**
```bash
erl -sname mynode -setcookie mysecret
```

**Run code non-interactively and exit:**
```bash
erl -noshell -eval "io:format('Hello~n'), erlang:halt()."
```

**Start with application configuration:**
```bash
erl -config sys.config -s my_app start
```

**Start a remote shell connected to another node:**
```bash
erl -remsh existing_node@hostname -sname client
```

**Call a module function at startup:**
```bash
erl -s module_name function_name arg1 arg2
```

**Start as a hidden distributed node:**
```bash
erl -sname hidden_node -hidden -setcookie mysecret
```

## Important Notes

- **Magic Cookie**: Distributed nodes require matching magic cookies for communication (set with `-setcookie`)
- **Security Warning**: Distributed nodes without `-proto_dist inet_tls` are vulnerable to attacks. Use TLS for production
- **Arguments** are divided into three types: emulator flags (start with `+`), init flags (start with `-`), and plain arguments (after `--` or `-extra`)
- **Code Path**: Use `-pa` to prepend paths (note: order is reversed), `-pz` to append, or set `ERL_LIBS` environment variable
- **Boot Script**: Default is `$ROOT/bin/start.boot`. Use `-boot` to specify a custom boot file
- **Node Names**: With `-name`, use fully qualified names (e.g., `node@host.example.com`). With `-sname`, use short names (e.g., `node@localhost`)
