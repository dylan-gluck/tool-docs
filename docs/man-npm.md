# npm - JavaScript Package Manager

npm is the package manager for the Node JavaScript platform. It places modules where Node can find them and manages dependency conflicts intelligently. npm is extremely configurable and used primarily to publish, discover, install, and develop Node programs.

## Common Use Cases

- **Install dependencies**: `npm install` reads `package.json` and installs all required packages
- **Add a package**: `npm install <package-name>` to add a specific dependency to your project
- **Run scripts**: `npm run <script-name>` executes scripts defined in `package.json`
- **Publish packages**: `npm publish` uploads your code to the npm registry
- **Manage configuration**: `npm config get/set/list` to view or modify npm settings

## Essential Flags

- `--save-prod` or `-S`: Save package as a production dependency (default for install)
- `--save-dev`: Save package as a development dependency for devDependencies
- `--save-optional`: Save package as an optional dependency
- `--global` or `-g`: Install package globally instead of locally to current project
- `--save-exact` or `-E`: Save exact version instead of using semver ranges
- `--dry-run`: Show what would be done without making changes
- `--json`: Output results in JSON format
- `--workspaces`: Run command in all workspaces
- `--ignore-scripts`: Skip running lifecycle scripts during install

## Practical Examples

```bash
# Install all dependencies from package.json
npm install

# Install and save a new package as production dependency
npm install lodash

# Install as development dependency (for tools/tests)
npm install --save-dev jest

# Run a test script defined in package.json
npm run test

# Run a custom script
npm run build

# Search for packages in the registry
npm search express

# View installed packages
npm ls

# Update all packages to latest versions
npm update

# Publish your package to npm registry
npm publish

# Set npm configuration
npm config set registry https://custom-registry.com

# View all npm configuration
npm config list

# Check for outdated packages
npm outdated

# Remove a package
npm uninstall lodash
```

## Installation Modes

npm operates in two modes:

- **Local mode** (default): Packages install to `./node_modules` with binaries in `./node_modules/.bin`
- **Global mode** (`--global` or `-g`): Packages install to `$npm_config_prefix/lib/node_modules` with binaries in `$npm_config_prefix/bin`

## Configuration

npm reads configuration from five sources (in priority order):

1. Command line switches: `npm install --key=value`
2. Environment variables: `export npm_config_key=value`
3. User config file: `~/.npmrc`
4. Global config file: `/etc/npmrc`
5. Default configuration

## Important Notes

- npm uses the public npm registry at `https://registry.npmjs.org` by default
- Native modules requiring C++ compilation need `node-gyp`, Python, and a build chain (GCC on Unix, Visual Studio C++ on Windows)
- Use `npm help <command>` for detailed help on any command
- Use `npm help config` for extensive configuration options
- Package dependencies using git URLs require git to be installed
