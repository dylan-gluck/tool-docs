# coreutils - GNU Core Utilities

**One-line description**: Collection of essential Unix command-line tools for file manipulation, text processing, and system operations (ls, cat, grep, sed, awk, find, etc.).

## Common Use Cases

- **List files and directories** with various sorting and formatting options
- **View and manipulate file contents** (concatenate, cut, paste, split)
- **Search and filter text** patterns in files and streams
- **Transform and process data** with stream editors and text tools
- **Find files** by name, size, modification time, or other attributes

## Essential Commands

| Command | Purpose |
|---------|---------|
| `ls` | List directory contents with options for detailed format, sorting, and recursive display |
| `cat` | Concatenate and display file contents; useful for combining multiple files |
| `grep` | Search for text patterns in files using regular expressions (basic or extended) |
| `sed` | Stream editor for filtering and transforming text using substitution and deletion rules |
| `awk` | Text processing language for pattern scanning and data extraction from fields |
| `find` | Recursively search directories for files matching specified criteria |
| `cut` | Extract columns or fields from files based on delimiter or character position |
| `sort` | Sort lines in files alphabetically, numerically, or by custom keys |
| `wc` | Count words, lines, characters, and bytes in files |
| `head/tail` | Display first or last N lines of files; useful for previewing large files |

## Practical Examples

**List files with details and human-readable sizes**:
```bash
ls -lh
```
Shows file permissions, owner, size in MB/GB, and modification date.

**Search for a pattern across multiple files**:
```bash
grep -r "search_term" /path/to/directory
```
Recursively searches all files in a directory for the specified pattern.

**Replace text in a file using sed**:
```bash
sed 's/old_text/new_text/g' filename
```
Substitutes all occurrences of `old_text` with `new_text` in a file.

**Extract specific columns from CSV file**:
```bash
cut -d',' -f1,3 data.csv
```
Extracts columns 1 and 3 from a comma-separated file.

**Find files modified in the last 7 days**:
```bash
find /path -type f -mtime -7
```
Locates regular files modified within the last 7 days.

**Count lines in a file**:
```bash
wc -l filename
```
Displays the number of lines in the specified file.

**Process data by columns using awk**:
```bash
awk -F',' '{print $1, $3}' data.csv
```
Prints columns 1 and 3 from a CSV file, specifying comma as field separator.

## Important Notes

- Most coreutils commands accept input from files or stdin, allowing them to be chained with pipes (`|`)
- Regular expressions in `grep` and `sed` support extended syntax with the `-E` flag
- The `find` command is extremely powerful but can be resource-intensive on large directory trees; consider using `-maxdepth` to limit search depth
- Many coreutils tools have performance differences when processing very large files; `awk` and `sed` are generally faster for stream processing than pipes to multiple commands
- Most commands preserve file permissions and ownership unless explicitly modified
