# Prisma Language Server

Language server that implements the Language Server Protocol (LSP) for Prisma schema files, providing IDE support with autocomplete, IntelliSense, formatting, and linting across any LSP-compatible editor.

## Common Use Cases

- Set up IDE support for Prisma schema files in VS Code and other LSP-compatible editors
- Enable autocomplete and IntelliSense for Prisma schema syntax
- Apply automatic formatting and linting to `.prisma` files
- Integrate Prisma development tools into custom editor environments
- Run as a background language server over stdio for editor integration

## Installation

```bash
npm install -g @prisma/language-server
```

Requires Node.js 20 or higher.

## Running the Server

```bash
# Start language server listening over stdio (for editor integration)
prisma-language-server --stdio
```

The server runs as a background process communicating via stdin/stdout, typically managed by editor extensions rather than directly by users.

## Key Features

- **Autocomplete & IntelliSense**: Full schema syntax completion and suggestions
- **Schema Validation**: Real-time linting and error detection in `.prisma` files
- **Code Formatting**: Automatic formatting for Prisma schema syntax
- **Editor Integration**: Works with any LSP-compatible editor (VS Code, Neovim, etc.)
- **Language Support**: Full support for Prisma schema language features

## Important Notes

- This is a language server tool, typically not invoked directly—managed by editor extensions or IDE implementations
- Uses the VSCode Language Server Protocol (version 8.1.0)
- Part of the larger Prisma language-tools ecosystem
- Published automatically to npm via GitHub Actions
- Open source under Apache-2.0 license with repository at `https://github.com/prisma/language-tools`

## For Development

Contributing to the language server requires:
- Running `npm run watch` to rebuild on changes
- VS Code debug configurations for testing server and extensions
- Unit tests via `npm test`
