# Current layout and observed problems

Observed on the primary macOS workstation, 2026-12-03.

## How it works

- `~/dotfiles` is a symlink to the checkout. The repository follows an install
  prefix (FHS-style) layout: `etc/`, `share/`, `bin/`, `var/`.
- `~/.local` acts as that prefix:

  | Path | Kind |
  |------|------|
  | `~/.local/etc` | symlink to `~/dotfiles/etc` |
  | `~/.local/share` | symlink to `~/dotfiles/share` |
  | `~/.local/bin` | real directory (pipx and personal executables) |
  | `~/.local/state` | real directory (written by tools) |

- Home-directory dotfiles are individual symlinks into `~/dotfiles/etc/`:
  `.bash_profile`, `.bashrc`, `.bash_logout`, `.gitconfig`, `.gitignore`,
  `.inputrc`, `.editorconfig`, `.editrc`, `.pdbrc`. IPython profile files are
  linked individually under `~/.ipython/profile_default/`.
- `~/.local/etc/bashrc.d` is hardcoded in:
  - `etc/bash_profile.bash` (`BASH_CONFIG_DIR` and the `.debug` flag path)
  - `etc/bashrc.bash` (`BASH_CONFIG_DIR`)
  - `etc/bash_logout.bash` (the `.debug` flag path)
  - `tests/shell/conftest.py` and `tests/shell/test_dotfiles.py`

## Strengths

- **Simple model:** it works like `/usr/local`, with one prefix holding
  `bin`, `etc`, `share` and `var`.
- **Fast deployment:** two directory links deploy everything under `etc/` and
  `share/`, so a new file in the repository is live immediately.
- **Fits the workflow:** editing through symlinks, `cddotfiles`, committing and
  syncing other machines all work
  ([decision 0001](../../design/decisions/0001-preserve-shared-source-workflow.md)).
- **Already partly XDG:** `~/.local/bin`, `~/.local/share` and `~/.local/state`
  are the XDG default locations already.
- **Proven:** it works today, and the Tart guest suites check it.

## Problems

1. **Tool data lands in the repository.** `~/.local/share` is the default
   `XDG_DATA_HOME`. Because it is linked to the repository, tools write
   there. Observed untracked content:
   - `share/uv/python/` (cpython 3.11–3.14) and `share/uv/tools/`: uv's data
     directory
   - `share/claude/`, `share/man/`, `share/bash-completion/`
2. **Nothing else reads `~/.local/etc`.** Only this repository's own scripts
   look there, so every other application still needs its own symlink in
   `$HOME`.
3. **Drift:**
   - (Not drift.) `~/.vimrc` is a real file, not a link: `etc/vimrc` says to
     copy it to `~/.vimrc` and adapt it per machine.
   - `~/.config/git/ignore` contains `**/.claude/settings.local.json`, but git
     ignores that file because `core.excludesFile = ~/.gitignore` takes
     precedence. The rule never applies.
   - `~/.config/bash/login.debug` is left over from an earlier experiment.
4. **Hardcoded paths** (#12): moving the checkout or the prefix requires
   hand-made links.
