# Neovim tldr Guide

Neovim is a highly extensible text editor and hyperextensible Vim clone built for modern development.

## Common Use Cases

- Edit files with powerful modal editing and extensive customization
- Use as a drop-in replacement for Vim with additional features
- Create custom configurations with Lua scripting
- Build plugins for extended functionality
- Work with LSP (Language Server Protocol) for IDE-like features

## Essential Flags

| Flag | Purpose |
|------|---------|
| `-c <cmd>` | Execute an ex command after loading the file |
| `-u <vimrc>` | Use specified init file instead of default |
| `-U <gvimrc>` | Use specified gvimrc file (GUI init) |
| `-N` | Non-compatible mode (default in Neovim) |
| `-d` | Open files in diff mode (requires 2+ files) |
| `-R` | Open files in read-only mode |
| `-l` | Treat input as Lisp code (deprecated) |
| `+<cmd>` | Execute ex command before displaying first file |
| `-S <script>` | Source a session or script file on startup |
| `-es` | Ex mode for scripting (no UI) |

## Practical Examples

**Open a file in Neovim**
```bash
nvim myfile.txt
```

**Open multiple files in split windows**
```bash
nvim -O file1.txt file2.txt
```

**Open files in diff mode**
```bash
nvim -d file1.txt file2.txt
```

**Execute a command on startup**
```bash
nvim +10 myfile.txt    # Jump to line 10
nvim +/pattern file.txt # Jump to first match of pattern
```

**Open with custom configuration**
```bash
nvim -u /path/to/init.lua myfile.txt
```

**Run in headless mode (no UI)**
```bash
nvim -es -c "echo 'Hello'" >/dev/null
```

**Open read-only to view a file safely**
```bash
nvim -R /etc/important.conf
```

## Important Notes

- Neovim uses Lua as its primary scripting language (instead of VimL)
- Configuration file is typically `~/.config/nvim/init.lua`
- Use `:help` inside Neovim to access built-in documentation
- Neovim is fully backward compatible with Vim but offers enhanced features
- Exit Neovim with `:q` (quit) or `:q!` (quit without saving)
- Use `:wq` to write and quit, or `ZZ` in normal mode
- Plugin manager like `packer.nvim` or `lazy.nvim` is recommended for managing plugins
- LSP setup requires separate installation and configuration of language servers
