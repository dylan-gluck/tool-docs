# pnpm - Fast, disk space efficient package manager

A performant npm alternative with monorepo support, strict dependency resolution, and optimal disk space usage through content-addressable storage.

## Common Use Cases

- Install project dependencies quickly with strict dependency isolation
- Manage monorepos with workspace support across multiple packages
- Save disk space through symlinked node_modules structure
- Create reproducible installs with lock files
- Publish packages to npm registry

## Essential Flags

| Flag | Purpose |
|------|---------|
| `--save, -S` | Add package to dependencies in package.json |
| `--save-dev, -D` | Add package to devDependencies |
| `--save-peer, -P` | Add package to peerDependencies |
| `--global, -g` | Install globally in system |
| `--workspace` | Run command across all workspace packages |
| `--recursive, -r` | Run command in each package of a workspace |
| `--filter <pattern>` | Filter packages in workspace by name/path |
| `--frozen-lockfile` | Fail if lock file would be modified |
| `--no-strict-peer-dependencies` | Ignore unmet peer dependencies |

## Practical Examples

**Install all dependencies:**
```bash
pnpm install
# or shorthand
pnpm i
```

**Add a new package to dependencies:**
```bash
pnpm add lodash
# Add to devDependencies
pnpm add --save-dev typescript
```

**Run scripts defined in package.json:**
```bash
pnpm run build
pnpm run test
# Shorthand for common scripts
pnpm start
```

**Manage monorepos - run command in specific workspace:**
```bash
pnpm --filter @workspace/package-name run build
pnpm --filter "./packages/*" run test
```

**Install globally:**
```bash
pnpm add -g @angular/cli
pnpm remove -g @angular/cli
```

**Update dependencies:**
```bash
pnpm update
pnpm up react@latest
```

## Important Notes

- **Lock file**: Always commit `pnpm-lock.yaml` to version control for reproducible installs
- **Workspace**: Use `pnpm-workspace.yaml` to define workspace packages and hoisting rules
- **Node modules**: pnpm creates a strict node_modules structure - check `pnpm config get` for customization
- **Global packages**: Located in `pnpm store path` - verify with `pnpm config get global-dir`
- **Performance**: pnpm links packages from a global store, making it faster than npm/yarn for repeated installs
