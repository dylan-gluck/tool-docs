# cbonsai

**A beautifully random bonsai tree generator that displays animated tree growth in the terminal.**

## Common Use Cases

- Generate random bonsai trees with ASCII art animation
- Watch step-by-step tree growth with live mode
- Create a screensaver of continuously growing trees
- Customize tree appearance with colors, leaves, and parameters
- Save and load tree generation progress

## Essential Flags

| Flag | Description |
|------|-------------|
| `-l, --live` | Show each step of tree growth in real-time |
| `-t, --time=TIME` | Wait TIME seconds between growth steps in live mode (default: 0.03) |
| `-i, --infinite` | Keep generating trees infinitely |
| `-w, --wait=TIME` | Wait TIME seconds between tree generations in infinite mode (default: 4.00) |
| `-S, --screensaver` | Screensaver mode (combines `-li` and quits on keypress) |
| `-m, --message=STR` | Attach a custom message next to the tree |
| `-c, --leaf=LIST` | Comma-separated characters for leaves (default: `&`) |
| `-k, --color=LIST` | Four color indices (0-255) for dark leaves, dark wood, light leaves, light wood |
| `-M, --multiplier=INT` | Branch multiplier 0-20 (higher = more branching, default: 5) |
| `-L, --life=INT` | Life span 0-200 (higher = more growth, default: 32) |
| `-s, --seed=INT` | Seed random number generator for reproducible trees |
| `-b, --base=INT` | ASCII plant base to use (0 = none) |
| `-p, --print` | Print final tree to terminal when finished |
| `-W, --save=FILE` | Save progress to file |
| `-C, --load=FILE` | Load progress from file |

## Practical Examples

```bash
# Generate a single tree with animation
cbonsai -l

# Generate trees continuously with 2-second delays
cbonsai -i -w 2

# Screensaver mode (quit with any keypress)
cbonsai -S

# Highly branched tree with custom message
cbonsai -l -M 15 -m "My Bonsai"

# Colored tree with custom leaves
cbonsai -l -c "🍃,*" -k "1,2,10,11"

# Generate reproducible tree using seed
cbonsai -l -s 12345

# Customize growth characteristics
cbonsai -l -M 8 -L 50

# Print final tree to stdout
cbonsai -l -p
```

## Important Notes

- In screensaver mode (`-S`), press any key to exit
- Time values must be larger than 0 for live mode
- Color indices range from 0-255 depending on terminal color support
- Leaf list accepts comma-delimited strings for variety
- Default save location: `$XDG_CACHE_HOME/cbonsai` or `$HOME/.cache/cbonsai`
- Use `--seed` to generate identical trees for reproducibility
