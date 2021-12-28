This page documents extended / advanced configurations for specific sources. 

The configurations here are user-maintained and not guaranteed to work. If something is broken, fix it! If something is missing, add it!

# HTML 

## djhtml 
### set tabwidth from buffer shiftwidth 
Helpful when you have projects with different tabwidth in HTML, often in combination with `.editorconfig`. 
```lua
null_ls.builtins.formatting.djhtml.with({
    extra_args = function(params)
        return {
            "--tabwidth",
            vim.api.nvim_buf_get_option(params.bufnr, "shiftwidth"),
        }
    end,
}),
```

# Rust

## rustfmt

### specifying edition

> Note: If you are using `rust-analyzer`, format with `rust-analyzer`. It reads edition from `Cargo.toml`.

Choose one of the following:

1. specify in [`rustfmt.toml`](https://rust-lang.github.io/rustfmt/?version=v1.4.38&search=).

```toml
edition = "2021"
```

2. hardcode it.

```lua
null_ls.builtins.formatting.rustfmt.with({
  extra_args = { "--edition=2021" }
}
```

3. read from `Cargo.toml`.

```lua
null_ls.builtins.formatting.rustfmt.with({
  extra_args = function(params)
    local cargo_toml = params.root .. "/" .. "Cargo.toml"
    local fd = vim.loop.fs_open(cargo_toml, "r", 438)
    if not fd then
      return
    end
    local stat = vim.loop.fs_fstat(fd)
    local data = vim.loop.fs_read(fd, stat.size, 0)
    vim.loop.fs_close(fd)
    for _, line in ipairs(vim.split(data, "\n")) do
      local edition = line:match([[^edition%s*=%s*%"(%d+)%"]])
      if edition then
        return { "--edition=" .. edition }
      end
    end
  end
}
```
