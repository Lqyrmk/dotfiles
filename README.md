# dotfiles

Personal configuration managed with [chezmoi](https://www.chezmoi.io/).

## Setup

Install `git` and `chezmoi`, then:

```sh
git clone <repo-url> ~/.local/share/chezmoi
chezmoi init
chezmoi apply --dry-run --verbose
chezmoi apply
```

If the repository is cloned elsewhere, run `chezmoi --source <path> init` instead.

`chezmoi init` creates `~/.config/chezmoi/chezmoi.toml` and prompts for the values used by the
templates:

| Key | Used for | Default |
|---|---|---|
| `gitName`, `gitEmail` | `~/.gitconfig` | none |
| `vimExe`, `vimIcon` | Windows Terminal Vim profile | none |
| `nodeDir` | `~/.npmrc` cache and prefix | `~/.node` |
| `wslDistro` | WezTerm WSL shortcut | `Ubuntu` |
| `proxyUrl` | PowerShell 7 profile | empty (proxy disabled) |

To change them later, edit `[data]` in `~/.config/chezmoi/chezmoi.toml` and run `chezmoi apply`.

## Layout

Source paths follow chezmoi naming rules: `dot_` adds a leading dot to the target name
(`dot_vimrc` → `~/.vimrc`), `readonly_` preserves a read-only target attribute, and `.tmpl` marks
a Go template rendered by `chezmoi apply`. Files under `AppData/` map to `%APPDATA%` and
`%LOCALAPPDATA%` on Windows.

## Managed files

| Target | Purpose |
|---|---|
| `~/.wezterm.lua` | WezTerm |
| `~/.config/starship.toml` | Starship prompt |
| `~/.config/winfetch/config.ps1` | winfetch |
| `~/.config/git/ignore` | Global Git ignore rules |
| `~/.gitconfig` | Git identity, LFS filters, `safe.directory` |
| `~/.vimrc` | Vim undo files |
| `~/.npmrc` | npm registry, cache, and prefix |
| `~/.wslconfig` | WSL 2 networking mode |
| `~/AppData/Roaming/nushell/` | Nushell config and Starship autoload |
| `~/AppData/Roaming/Code/User/` | VS Code settings and keybindings |
| `~/AppData/Local/Packages/Microsoft.WindowsTerminal_8wekyb3d8bbwe/LocalState/settings.json` | Windows Terminal |
| `~/Documents/PowerShell/Microsoft.PowerShell_profile.ps1` | PowerShell 7 profile |

## Usage

```sh
chezmoi status
chezmoi diff --no-pager
chezmoi edit ~/.vimrc
chezmoi add ~/.wezterm.lua
chezmoi apply
```

Use `chezmoi edit` for templated targets. `chezmoi add` copies the rendered file into the source
and would replace the template with literal values.
