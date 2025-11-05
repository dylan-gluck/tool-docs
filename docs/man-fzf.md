# fzf - Fuzzy Finder

**Description**: A command-line fuzzy finder that lets you search and select from lists of items interactively with real-time filtering.

## Common Use Cases

- Search and select files from the command line
- Find and switch between git branches quickly
- Search command history and re-execute commands
- Filter through lists of processes, environments, or configuration options
- Integrate fuzzy finding into shell scripts and pipelines

## Essential Flags

`-m, --multi`
Select multiple items (enabled by default in many contexts)

`-x, --extended`
Enable extended search mode for fuzzy matching with operators

`-i, --ignore-case`
Case-insensitive search matching

`-q, --query STRING`
Start with initial search query pre-filled

`-1, --select-1`
Automatically select the item if only one match exists

`-0, --exit-0`
Exit with code 0 even if no item was selected

`--preview COMMAND`
Display a preview window using the specified command

`--bind KEYS`
Custom key bindings (example: `ctrl-/:toggle-preview`)

`--height PERCENT`
Set the height of the fzf window (percentage or fixed lines)

## Practical Examples

**Find and open a file in the current directory**:
```bash
vim $(find . -type f | fzf)
```

**Search git branches and checkout**:
```bash
git checkout $(git branch | fzf)
```

**Kill a process by name**:
```bash
kill -9 $(ps aux | fzf | awk '{print $2}')
```

**Search command history and execute**:
```bash
fzf --bind 'enter:execute-silent({})+abort' < <(history)
```

**Preview files before opening**:
```bash
fzf --preview 'cat {}' --preview-window right:50%
```

**Select multiple files**:
```bash
fzf --multi --preview 'head -20 {}' | xargs cat
```

**Search with custom prompt**:
```bash
ls | fzf --prompt "Select file: " --query "*.txt"
```

## Important Notes

- fzf integrates seamlessly with pipes and command substitution using `$(fzf)`
- The preview window requires external commands (cat, head, etc.) to display content
- Use `--multi` to select multiple items; confirm with Tab then Enter
- Custom keybindings can be created with `--bind` for more complex workflows
- fzf respects `.gitignore` and respects your shell environment for maximum compatibility
