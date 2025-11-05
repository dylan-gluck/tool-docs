# usage - Display disk usage statistics

A utility for showing disk space usage of files and directories, with multiple sorting and formatting options for analyzing storage consumption.

## Common Use Cases

- Display total disk usage of the current directory and subdirectories
- Find the largest files or directories consuming disk space
- Sort usage results by size, name, or modification time
- Generate human-readable output with automatic unit conversion (KB, MB, GB)
- Recursively analyze directory hierarchies to identify space hogs

## Essential Flags

- `-h, --human-readable`: Display sizes in human-readable format (K, M, G)
- `-s, --summarize`: Only show total for each argument, not individual files
- `-a, --all`: Show all files, not just directories
- `-S, --separate-dirs`: Don't include size of subdirectories in directory totals
- `-r, --reverse`: Reverse sort order (smallest to largest)
- `-c, --total`: Print total size of all arguments at the end
- `-d, --max-depth=N`: Limit recursion depth to N levels

## Practical Examples

**Show usage of current directory with human-readable sizes:**
```bash
usage -h
```

**Display only the total size of a directory:**
```bash
usage -sh /path/to/directory
```

**Find largest directories, limited to 2 levels deep:**
```bash
usage -h -d 2 /path/to/directory
```

**Show all files sorted from largest to smallest:**
```bash
usage -ha
```

**Display usage of multiple directories with total:**
```bash
usage -hc /home /var /tmp
```

**Reverse sort to show smallest items first:**
```bash
usage -hr /path/to/directory
```

## Important Notes

- By default, only directories are shown; use `-a` to include all files
- Subdirectories are included in parent directory totals unless `-S` is used
- The tool may require appropriate read permissions to access directories
- Large directory hierarchies may take time to process completely
