# lnk - Create symbolic or hard links

A utility for creating links to files and directories. Supports both symbolic (soft) and hard links with various options for handling existing files and permissions.

## Common Use Cases

- Create a symbolic link to a file or directory
- Create a hard link to a file
- Link with automatic parent directory creation
- Override existing links
- Create relative or absolute symbolic links

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-s` | Create a symbolic link (default is hard link) |
| `-f` | Force creation, overwriting existing destination |
| `-i` | Interactive mode, prompt before overwriting |
| `-n` | Do not overwrite existing file |
| `-v` | Verbose output showing what is being linked |
| `-P` | Create link to the file itself (don't follow symlinks) |
| `-L` | Follow symbolic links in the source |
| `-h` | Display help information |

## Practical Examples

**Create a symbolic link:**
```bash
lnk -s /path/to/original /path/to/link
```

**Create a hard link:**
```bash
lnk /path/to/original /path/to/link
```

**Create a symlink and overwrite if it exists:**
```bash
lnk -s -f /path/to/original /path/to/link
```

**Create a symlink with verbose output:**
```bash
lnk -s -v /path/to/original /path/to/link
```

**Interactive mode with confirmation:**
```bash
lnk -s -i /path/to/original /path/to/link
```

**Create relative symbolic link:**
```bash
lnk -s ../original ./link
```

## Important Notes

- Symbolic links (`-s`) are more portable across systems but can break if the original moves
- Hard links create a direct reference to the inode and cannot link across filesystems
- Use `-f` carefully as it will overwrite existing files without backup
- Interactive mode (`-i`) is safer when dealing with existing files
- Relative paths in symlinks are useful for portability within directory structures
