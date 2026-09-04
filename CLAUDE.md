# CLAUDE.md

Personal dotfiles, configuration templates, and utilities repository for Tim Kutcher.

## Repository Overview

| Directory | Purpose |
|---|---|
| `rc/` | Modular shell configuration files (aliases, env vars, functions, prompt) |
| `linting/` | Shared lint/format configs (ESLint, Prettier) |
| `ignores/` | Reusable `.gitignore` templates (general, Python, Node) |
| `obsidian/` | Obsidian app-level configs (themes, snippets) symlinked into vaults |
| `scripts/` | Utility Python scripts |
| `keys/` | Public SSH keys |
| `gfx/` | Avatar and headshot images |

## Key Files

- **`rc/aliases.sh`** — Shell aliases for git, navigation, Python, and common typos
- **`rc/env.sh`** — Environment variable defaults (locale, Python venv, editor)
- **`rc/funs.sh`** — Shell utility functions (`mkcd`, `cdl`, `svnclone`)
- **`rc/p10k.zsh`** — Powerlevel10k prompt configuration
- **`scripts/inbox_gather.py`** — Moves files from TurboScan dropoff to inbox with date-prefixed names; uses `TK_TURBOSCAN_DIR` and `TK_INBOX_DIR` env vars
- **`obsidian/TKTheme/`** — Obsidian theme for `tk-vault`; colors are ported from
  `tkutcher.com`'s brand tokens (`git-repos/tkutcher.com/src/brand.css`). Symlinked in:
  `ln -sfn ~/TK/git-repos/tkutcher/obsidian/TKTheme ~/TK/tk-vault/.obsidian/themes/TKTheme`


## Conventions

- Commit messages use prefixes: `feat:`, `fix:`, `refactor:`, `task:`, `docs:`
- Python scripts are formatted with Black
- Shell files live in `rc/` and are meant to be sourced by machine-specific rc files (not executed directly)
- App configs (Obsidian, etc.) live under their own top-level folder (e.g. `obsidian/`) and get symlinked into place rather than copied, so edits at the install location flow straight back into git
