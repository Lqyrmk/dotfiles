# dotfiles

Personal configuration managed with [chezmoi](https://www.chezmoi.io/).

## New machine

Install `git`, `chezmoi`, and the applications you want to configure (Nushell, PowerShell 7,
WezTerm, Windows Terminal, VS Code, Vim), then clone the repository and initialize chezmoi:

```sh
git clone <repo-url> ~/.local/share/chezmoi
chezmoi init
chezmoi apply --dry-run --verbose
chezmoi apply
```

If the repository is cloned elsewhere, run `chezmoi --source <path> init` instead.

`chezmoi init` creates `~/.config/chezmoi/chezmoi.toml`, stores `sourceDir`, and prompts for the
values used by the templates:

| Key | Used for | Default |
|---|---|---|
| `gitName`, `gitEmail` | `~/.gitconfig` | none |
| `vimExe`, `vimIcon` | Windows Terminal Vim profile | none |
| `nodeDir` | `~/.npmrc` cache and prefix | `~/.node` |
| `wslDistro` | WezTerm WSL shortcut | `Ubuntu` |
| `proxyUrl` | PowerShell 7 profile | empty (proxy disabled) |

The same local configuration can be created or edited by hand:

```toml
# ~/.config/chezmoi/chezmoi.toml
sourceDir = "~/.local/share/chezmoi"

[data]
gitName = "Your Name"
gitEmail = "you@example.com"
vimExe = 'C:\Program Files\Vim\vim91\vim.exe'
vimIcon = 'C:\Program Files\Vim\vim91\bitmaps\vim.ico'
nodeDir = 'C:\Program Files\nodejs'
wslDistro = "Ubuntu"
proxyUrl = ""
```

To change these values later, edit `[data]` in `~/.config/chezmoi/chezmoi.toml` and run
`chezmoi apply`.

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
chezmoi edit ~/.wezterm.lua
chezmoi add ~/.config/starship.toml
chezmoi apply
```

Use `chezmoi edit` for templated targets. `chezmoi add` copies the rendered target into the source
and replaces templates with literal values.

Commit source changes with Git. On another machine, `chezmoi update` pulls the repository and
applies the changes.
