# [fzf-lua](https://github.com/ibhagwan/fzf-lua)

By default, makes LSP requests asynchronously within an FZF popup, which causes issues for null-ls. Can be made to work with the following config option:

```lua
require("fzf-lua").setup({
    lsp = {
        -- make lsp requests synchronous so they work with null-ls
        async_or_timeout = 3000,
    },
})
```