# Workspaces for Neovim

Named workspaces and sessions saved with native `:mksession`. The package requires `nvim-editor-core`. Call `require("nvim_workspaces").setup()` to register session and workspace commands. The package uses the profile's existing `sessions-v2` state directory.

<!-- package-keys -->
## Developer profile shortcuts

`<leader>` is Space.

| Key | Mode | Action |
| --- | --- | --- |
| `<leader>ws` | n | Save session |
| `<leader>wr` | n | Restore session |
| `<leader>wl` | n | Restore last session |
| `<leader>wD` | n | Delete current session |
| `<leader>wf` | n | Find session |
| `<leader>wL` | n | Import legacy session |
| `<leader>ww` | n | Find workspace |
| `<leader>wa` | n | Add workspace |
<!-- /package-keys -->
