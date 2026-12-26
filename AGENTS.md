# AGENTS.md

Repository notes for coding agents maintaining this dotfiles repository.

## Scope

This is a public chezmoi source repository. Source files map to targets under `$HOME` and are
applied with `chezmoi`. The repository targets Windows (PowerShell 7, Nushell, WezTerm, Windows
Terminal, VS Code, Vim, Git, npm); keep edits working on that setup.

## Conventions

- Keep the repository safe to publish. Never track real names, email addresses, usernames, machine
  names, absolute paths, proxy addresses, or credentials. Keep those values in the local
  `~/.config/chezmoi/chezmoi.toml` instead.
- Template user- or machine-specific values. Declare the variable with `promptStringOnce` in
  `.chezmoi.toml.tmpl` (with a generic default where possible), render it as `{{ .name }}`, and
  quote or `toJson` it for the target format.
- Follow chezmoi naming rules: `dot_` for a leading dot, `readonly_` for a read-only target
  attribute, and `.tmpl` for a Go template. Source paths mirror targets relative to `$HOME`.
- Tracked files are LF-only with no BOM. `.gitattributes` sets `* -text`; keep it and do not
  introduce CRLF.
- VS Code `settings.json` is JSONC; comments and trailing commas are intentional.
- `README.md` and `AGENTS.md` are repository docs and are excluded from application by
  `.chezmoiignore`.

## Editing

- Edit templated sources with `chezmoi edit <target>` or directly. Do not run `chezmoi add` on a
  templated target; it replaces the template with rendered literal values.
- For a new target, add its source with the proper chezmoi name, or use `chezmoi add` for a
  non-templated file and check it for machine-specific data.
- Update the README setup and variable tables when adding or removing template variables or
  targets.

## Checks

Before finishing:

```sh
chezmoi apply --dry-run --verbose
chezmoi apply
chezmoi status
chezmoi diff --no-pager
git status --short
```

`chezmoi status`, `chezmoi diff --no-pager`, and `git status --short` should be empty. Scan tracked
files and staged changes for personal data, and check that the edited templates still render.

## Git

- Work on branch `main` and keep the repository-local noreply identity configured for this repo.
- Use conventional commits (`feat(scope): ...`, `fix(scope): ...`, `docs: ...`).
- Commit normally on top of existing history. Do not rewrite history or push unless asked.
