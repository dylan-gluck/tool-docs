# cssmodules-language-server

Language server for autocompletion and go-to-definition functionality for CSS modules.

## Common Use Cases

- Jump to class name definitions in CSS/SCSS/SASS files from JavaScript/TypeScript code
- Get autocompletion for CSS module class names while typing
- View hover information showing CSS class comments and declarations
- Integrate language server support into editors like Neovim, VS Code, or coc.nvim

## Essential Features

- **definition**: Jump to the class name under cursor in CSS files
- **implementation**: Works the same as definition (useful as alternative to avoid conflicts)
- **hover**: Provides comments and direct declarations for CSS classes
- **camelCase conversion**: Optionally convert kebab-case CSS classes to camelCase in suggestions

## Supported Languages

- CSS (via PostCSS)
- SASS
- SCSS
- Stylus files (parsed as regular CSS)

## Configuration

### Initialization Options

The server accepts `initializationOptions` in your editor configuration:

```json
{
  "camelCase": true  // or "dashes" or false (default)
}
```

**camelCase values**:
- `true`: Convert `.btn__icon--mod` → `.btnIconMod`
- `"dashes"`: Convert `.btn__icon--mod` → `.btn__iconMod`
- `false` (default): Keep original `.btn__icon--mod`

### Neovim with nvim-lspconfig

```lua
require'lspconfig'.cssmodules_ls.setup {
  on_attach = custom_on_attach,
  init_options = { camelCase = 'dashes' }
}
```

**Note**: Disable definition provider if using TypeScript to avoid conflicts:
```lua
client.server_capabilities.definitionProvider = false
```

## Important Notes

- Requires Node.js and npm for installation
- Works best when configured in your editor's language server plugin
- May conflict with other LSPs providing definition support (disable this server's definitionProvider if needed)
- Extracted from the standalone `coc-cssmodules` plugin as a language server