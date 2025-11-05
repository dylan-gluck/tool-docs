# npm - Node Package Manager

**npm** is the package manager for JavaScript/Node.js, enabling you to install, manage, and distribute packages and dependencies for your projects.

## Common Use Cases

- Install project dependencies from `package.json`
- Install, update, or remove individual packages
- Publish your own packages to the npm registry
- Run scripts defined in `package.json`
- Manage project versions and metadata
- Work with private packages and registries

## Essential Flags & Commands

| Command | Description |
|---------|-------------|
| `npm install` | Install all dependencies listed in package.json |
| `npm install <package>` | Install a specific package and save to dependencies |
| `npm install --save-dev <package>` | Install as a development dependency |
| `npm install -g <package>` | Install globally (available system-wide) |
| `npm update` | Update all packages to latest versions |
| `npm uninstall <package>` | Remove a package and update package.json |
| `npm run <script>` | Execute a custom script from package.json |
| `npm start` | Run the start script (shorthand for `npm run start`) |
| `npm test` | Run the test script (shorthand for `npm run test`) |
| `npm list` | Show installed packages in tree format |
| `npm publish` | Publish your package to npm registry |
| `npm version <major\|minor\|patch>` | Bump version and create git tag |
| `npm search <keyword>` | Search for packages on npm registry |
| `npm info <package>` | View detailed information about a package |

## Practical Examples

```bash
# Initialize a new project (creates package.json)
npm init -y

# Install all dependencies
npm install

# Install and save a specific package
npm install lodash

# Install as a dev dependency
npm install --save-dev jest

# Install globally
npm install -g typescript

# Run a custom script
npm run build

# Run tests
npm test

# Update all packages
npm update

# Remove a package
npm uninstall axios

# Check for outdated packages
npm outdated

# Clean cache
npm cache clean --force

# View installed packages
npm list --depth=0
```

## Important Notes

- **package.json** is your project manifest; always commit it to version control
- **node_modules/** directory should be in .gitignore to keep repos lightweight
- Use `--save` (dependencies) for production code; use `--save-dev` for development tools
- Avoid global installs except for CLI tools; prefer local project dependencies
- Use `.npmrc` file to configure npm settings per project
- Always use a lockfile (`package-lock.json`) to ensure reproducible installs
- Prefixing commands with `npx` runs packages without installing globally

## Common Workflows

**Starting a new project:**
```bash
npm init -y
npm install --save-dev typescript jest
npm install express axios
```

**Publishing a package:**
```bash
npm login
npm version patch
npm publish
```
