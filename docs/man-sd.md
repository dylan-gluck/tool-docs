# sd - Intuitive Find and Replace

A modern, user-friendly alternative to `sed` for finding and replacing text in files. Designed to be more intuitive than traditional sed with straightforward syntax and sensible defaults.

## Common Use Cases

- Replace text patterns in files with simplified syntax
- Perform regex-based substitutions without sed's complexity
- Preview changes before applying them with the `--preview` flag
- Batch replace across multiple files
- Use capture groups for pattern-based replacements

## Essential Flags

- `-p, --preview` - Preview changes without modifying files
- `-i, --in-place` - Edit files in-place (with optional backup extension)
- `-e, --expression` - Use regular expressions for pattern matching
- `-s, --string-mode` - Treat input as a literal string (no regex)
- `-P, --pattern` - Specify the search pattern explicitly
- `-R, --replace` - Specify the replacement text explicitly

## Practical Examples

**Simple replacement in a file:**
```bash
sd 'old_text' 'new_text' file.txt
```

**Preview changes before applying:**
```bash
sd -p 'pattern' 'replacement' file.txt
```

**Replace in-place in a file:**
```bash
sd -i 'old' 'new' file.txt
```

**Replace with backup:**
```bash
sd -i.bak 'pattern' 'replacement' file.txt
```

**Regex replacement with capture groups:**
```bash
sd '(\w+)@example.com' '$1@newdomain.com' file.txt
```

**Replace across multiple files:**
```bash
sd -i 'find' 'replace' *.txt
```

## Important Notes

- By default, sd treats patterns as regular expressions; use `-s` flag for literal string matching
- The `-i` flag modifies files in-place; use `-p` to preview changes first
- Capture group references use `$1`, `$2` syntax instead of sed's `\1`, `\2`
- sd is case-sensitive by default; use regex flags like `(?i)` for case-insensitive matching
- Always preview changes with `-p` before using `-i` on important files
