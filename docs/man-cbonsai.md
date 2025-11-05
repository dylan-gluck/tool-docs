# cbonsai - Terminal Bonsai Tree Generator

Generate and display beautiful, growing bonsai trees in your terminal with interactive controls.

## Common Use Cases

- Display an animated bonsai tree that grows over time in your terminal
- Create a screensaver-like effect with customizable tree growth
- Generate multiple variations of procedurally unique bonsai trees
- Set branch color and styling for visual customization
- Save generated trees as ANSI art to files or share output

## Essential Flags

| Flag | Description |
|------|-------------|
| `-l, --life` | Set the maximum branch age/lifespan (default: 100) |
| `-s, --seed SEED` | Use a specific random seed for reproducible trees |
| `-i, --initial-velocity` | Control the starting growth velocity of branches |
| `-g, --gravity NUM` | Set gravity effect on branch growth (default: 0.5) |
| `-t, --time-step NUM` | Set animation time step interval |
| `--print` | Print final tree to stdout instead of animating |
| `--no-color` | Disable colored output |
| `-h, --help` | Show help message |

## Practical Examples

**Generate a simple animated bonsai tree:**
```bash
cbonsai
```

**Create a bonsai with specific seed for reproducibility:**
```bash
cbonsai --seed 42
```

**Generate a tree and print it (non-interactive):**
```bash
cbonsai --print
```

**Create a bonsai with longer lifespan (more branches):**
```bash
cbonsai --life 200
```

**Adjust gravity for more drooping branches:**
```bash
cbonsai --gravity 2.0
```

**Generate without color for plain text output:**
```bash
cbonsai --no-color --print > tree.txt
```

## Important Notes

- Press `q` to quit the animated display
- The tool uses procedural generation, so each run without a seed produces unique trees
- Use `--seed` with the same number to recreate the exact same tree
- The `--print` option is useful for saving tree output or piping to other tools
- Smaller `--life` values create more compact trees; larger values create fuller, more complex trees
- Gravity values higher than 1.0 create drooping effects; lower values create more upright growth
