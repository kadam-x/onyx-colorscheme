<p align="center"><img src="logo.svg" alt="onyx"></p>

> A modern, yet retro, medium-contrast dark colorscheme for Neovim featuring muted plum reds, vibrant mint greens, and crisp blues. Natively optimized for terminal transparency adapting to your favorite terminal's background color.

---

![](colorscheme.png)

## 📦 Installation

Using **lazy.nvim** — add the following to your Neovim plugin configuration:

```lua
return {
  {
    "kadam-x/onyx-colorscheme",
    lazy = false,
    priority = 1000,
    config = function()
      vim.opt.termguicolors = true
      -- vim.cmd([[colorscheme onyx]]) -- to set the theme permanently
    end,
  },
}
```

## ⚙️ Usage

```vim
vim.cmd[[colorscheme onyx]]
```
