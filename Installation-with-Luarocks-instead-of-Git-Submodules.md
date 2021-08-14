# Installation with Luarocks instead of Git submodules

### Installing Luarocks with Hererocks (recommended)
I recommend installing Luarocks using Hererocks.

you can install Hererocks through:
- luarocks repo(https://github.com/luarocks/hererocks) 
- OS package manager `yay -S hererocks`
- Packer.nvim

once installed, you can install Luarocks with it.


#### Install Luarocks and required packages
```bash
luarocks install nvim-client
```


Append luarocks paths to the xplr lua environment:
add this to `~/.config/xplr/plugins/init.lua` before requiring plugins:

at to top of init.lua:
```lua
  local handle = io.popen("luarocks path --lr-path")
    local luarocks_path = handle:read("*a")
    package.path = package.path .. ";" .. luarocks_path

    local handle = io.popen("luarocks path")
    local output = handle:read("*a")
    local luarocks_cpath = vim.split(output, "\n")
    local luarocks_cpath = luarocks_cpath[2]:gsub([[export LUA_CPATH=%']], "")
    local luarocks_cpath = luarocks_cpath:sub(1, #luarocks_cpath - 1)
    package.cpath = package.cpath .. ";" .. luarocks_cpath

```