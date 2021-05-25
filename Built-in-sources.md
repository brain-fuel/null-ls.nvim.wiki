# Using built-in sources

## Loading and registering

```lua
local null_ls = require("null-ls")
local sources = {null_ls.builtins.formatting.prettier}

null_ls.setup {sources = sources}
```

## Modifying filetypes

```lua
local null_ls = require("null-ls")

local prettier = null_ls.builtins.formatting.prettier
-- see the relevant built-ins file to see default filetypes
prettier.filetypes = {"html", "json", "yaml", "markdown"}

null_ls.setup {sources = {prettier}}
```

# Available built-in sources

## Formatting

- [lua-format](https://github.com/Koihik/LuaFormatter)

- [prettier](https://github.com/prettier/prettier)

- [prettier_d_slim](https://github.com/mikew/prettier_d_slim)

- [eslint_d](https://github.com/mantoni/eslint_d.js)

## Diagnostics

- [write-good](https://github.com/btford/write-good)

- [markdownlint](https://github.com/DavidAnson/markdownlint) via [markdownlint-cli](https://github.com/igorshubovych/markdownlint-cli)
