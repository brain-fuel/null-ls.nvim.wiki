# Neovim 0.8

The recommended approach is to use the new `vim.lsp.buf.format` API, which makes it easy to filter out servers you don't want to use for formatting:

```lua
local lsp_formatting = function(bufnr)
    vim.lsp.buf.format({
        filter = function(clients)
            -- filter out clients that you don't want to use
            return vim.tbl_filter(function(client)
                return client.name ~= "tsserver"
            end, clients)
        end,
        bufnr = bufnr,
    })
end

-- if you want to set up formatting on save, you can use this as a callback
local augroup = vim.api.nvim_create_augroup("LspFormatting", {})

-- add to your shared on_attach callback
local on_attach = function(client, bufnr)
    if client.supports_method("textDocument/formatting") then
        vim.api.nvim_clear_autocmds({ group = augroup, buffer = bufnr })
        vim.api.nvim_create_autocmd("BufWritePre", {
            group = augroup,
            buffer = bufnr,
            callback = function()
                lsp_formatting(bufnr)
            end,
        })
    end
end
```

Another way is to block a client's formatting capabilities in your `on_attach` callback. This approach is not recommended versus the other approaches mentioned here:

```lua
local on_attach = function(client, bufnr)
    if client.name == "tsserver" then                                                                                                   
        client.server_capabilities.document_formatting = false -- 0.7 and earlier
        client.server_capabilities.documentFormattingProvider = false -- 0.8 and hopefully later
    end
    -- rest of the initialization
end
```

# Neovim 0.7 and earlier

If a buffer is attached to more than one language server with formatting capabilities, Neovim's default formatting handler will ask you which server you want to use whenever you run `vim.lsp.buf.formatting()` or `vim.lsp.buf.formatting_sync()`. If you only want to use null-ls formatting, [you need to enable formatting only for the language server you choose to](https://github.com/neovim/nvim-lspconfig/wiki/Multiple-language-servers-FAQ#i-see-multiple-formatting-options-and-i-want-a-single-server-to-format-how-do-i-do-this). 