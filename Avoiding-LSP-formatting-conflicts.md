If a buffer is attached to more than one language server with formatting capabilities, Neovim's default formatting handler will ask you which server you want to use whenever you run `vim.lsp.buf.formatting()` or `vim.lsp.buf.formatting_sync()`. If you only want to use null-ls formatting, the simplest way to avoid the conflict is to disable the conflicting language server's formatting capabilities in its nvim-lspconfig `on_attach` callback.

For example, if you're using `tsserver` but only want to use null-ls for formatting:

```lua
require("lspconfig").tsserver.setup({
    on_attach = function(client)
        client.resolved_capabilities.document_formatting = false
        client.resolved_capabilities.document_range_formatting = false
    end,
})
```

This will make Neovim default to null-ls for formatting and disable the prompt. 