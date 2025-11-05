---
description: Fetch man page or help text for a CLI command. Returns raw documentation text.
argument-hint: "[tool]"
allowed-tools: Bash, Write, SlashCommand
---

# Fetch Man Page or Help Text

## Task Instructions

Your ONLY job is to retrieve the raw documentation text for a command. DO NOT write any files or create guides.

1. **Parse the arguments**:
   - `$1` = CLI tool name (required)
   - If `$1` is missing, return an error message

2. **Attempt to fetch man page**:
   - Run: Bash(`man $1`)
   - If successful, return the complete man page output
   - If man page doesn't exist (command fails), proceed to step 3

3. **Fallback to --help**:
   - If man page fails, run: Bash(`$1 --help`)
   - Return the complete help text output
   - If this also fails, return an error message indicating no documentation is available

4. **Return raw output**:
   - Return ONLY the raw man page or help text
   - DO NOT process, summarize, or format the output
   - DO NOT write any files
   - DO NOT create any guides

## Examples

**Usage**: `/tldr grep`
- Runs: Bash(`man grep`)
- Returns: Complete grep man page

**Usage**: `/tldr kubectl`
- Runs: Bash(`man kubectl`) (fails)
- Runs: Bash(`kubectl --help`)
- Returns: kubectl help text

## Important Notes

- This command ONLY fetches raw documentation
- Use ONLY Bash(`man [tool]`) or Bash(`[tool] --help`) - no other commands
- Return the exact text from man pages or help output
- DO NOT make up or infer any descriptions from memory
- All processing and guide creation is handled elsewhere
