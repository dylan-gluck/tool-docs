# sd - An intuitive find & replace CLI

`sd` is a modern find and replace tool that works with regexp patterns or literal strings. It modifies files in-place by default and can read from STDIN.

## Common Use Cases

- Replace text patterns in files with regexp support
- Perform literal string replacements with `-F` flag
- Preview changes before applying them with `-p` flag
- Replace only a limited number of occurrences per file with `-n`
- Apply regex flags like case-insensitivity or word boundaries

## Essential Flags

| Flag | Description |
|------|-------------|
| `-p, --preview` | Display changes in a human reviewable format before applying |
| `-F, --fixed-strings` | Treat FIND and REPLACE_WITH as literal strings (not regex) |
| `-n, --max-replacements <LIMIT>` | Limit replacements per file (0 = unlimited, default: 0) |
| `-f, --flags <FLAGS>` | Apply regex flags: c (case-sensitive), i (case-insensitive), m (multi-line), e (disable multi-line), s (. matches newlines), w (word boundaries) |
| `-h, --help` | Print help information |
| `-V, --version` | Print version |

## Practical Examples

**Preview replacements before applying:**
```bash
sd -p 'foo' 'bar' file.txt
```

**Replace literal strings (no regex interpretation):**
```bash
sd -F 'old.text' 'new.text' file.txt
```

**Case-insensitive replacement:**
```bash
sd -f i 'hello' 'hi' file.txt
```

**Replace only the first 2 occurrences per file:**
```bash
sd -n 2 'old' 'new' file.txt
```

**Replace with captured groups:**
```bash
sd '(\w+)@example\.com' '$1@newdomain.com' file.txt
```

**Read from STDIN:**
```bash
cat file.txt | sd 'foo' 'bar'
```

## Important Notes

- Files are modified **in-place by default** - use `-p` to preview changes first
- Without file arguments, `sd` reads from STDIN
- Use capture groups ($1, $2, etc.) for backreferences in replacements unless using `-F`
- Regex flags can be combined: `-f iw` for case-insensitive word-only matching
