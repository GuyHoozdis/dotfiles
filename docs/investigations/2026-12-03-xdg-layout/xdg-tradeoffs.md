# What an XDG migration would involve, and its tradeoffs

> Outcome: a full migration was rejected in
> [decision 0012](../../design/decisions/0012-no-full-xdg-layout.md). This page
> records the analysis as it stood before that decision; the current plan is in
> [findings](findings.md).

Not verified application by application. Confirm each application's actual
lookup rules before approving a migration (open question D7).

## What would change

The repository layout does not need to change. `etc/` can stay `etc/`; only
the link targets change. Renaming `etc/` alone is not XDG adoption
([requirements](../2026-11-10-shell-initialization/requirements.md#xdg-interpretation)).

| Component | Today | Under XDG |
|-----------|-------|-----------|
| Bash entrypoints | `~/.bash_profile`, `~/.bashrc` | Unchanged; Bash has no XDG support, so they remain as small entry files |
| Bash modules | `~/.local/etc/bashrc.d` (hardcoded) | `${XDG_CONFIG_HOME:-~/.config}/bash/bashrc.d`, with a fallback to the old path (#12) |
| git | `~/.gitconfig`, `~/.gitignore` + `core.excludesFile` | `~/.config/git/config` and `~/.config/git/ignore`, read natively |
| Vim | `~/.vimrc` (a per-machine copy of `etc/vimrc`) | `~/.config/vim/` (Vim 9.1 and later) |
| pip, gh, uv, iTerm2 | mixed | `~/.config/<app>`, read natively (iTerm2 already there) |
| IPython | `~/.ipython` | needs `IPYTHONDIR` |
| readline | `~/.inputrc` | needs `INPUTRC` |
| Python startup | `etc/pythonrc` | needs `PYTHONSTARTUP` |
| editorconfig, pdb, editline | `~/.editorconfig`, `~/.pdbrc`, `~/.editrc` | Stay in `$HOME`: no XDG support (editors find editorconfig by walking up directories) |
| Shared data | whole `~/.local/share` linked to the repository | Link only owned items, such as `share/rlwrap` |
| Backups and uninstall data | `var/` | `~/.local/state/dotfiles` |

Other required work:

- Update the shell test harness and tests that hardcode `~/.local/etc`.
- Migrate the links on each existing machine; the debug flag files move too.
- Handle `XDG_*` overrides correctly: the spec says relative paths are ignored.

## Pros of XDG

- **Fewer links:** applications that read `~/.config` find their configuration
  without per-file links, and `$HOME` has fewer dotfiles.
- **Separation:** config, data, state and cache are kept apart. The repository
  would own only config, so generated data such as uv's Pythons would stop
  landing in git.
- **Backup and relocation:** keep `~/.config`, skip `~/.cache`; one variable
  relocates a category.
- **Consistency:** behaves the same on Linux targets and containers, which
  matters for the deployment questions (D5, D7).

## Cons of XDG

- **Patchy macOS support:** many applications use `~/Library/Application
  Support` or `~/.name`. Bash, editorconfig and pdb have no XDG support, so the
  result is still a mix, plus the entry files in `$HOME`.
- **More links:** one link per application directory, instead of two directory
  links.
- **Environment variables have limited reach:** applications launched from the
  Dock, Spotlight or launchd do not see `IPYTHONDIR`, `INPUTRC` or
  `PYTHONSTARTUP` set in shell startup.
- **Migration cost:** links on every machine, test updates, and per-application
  verification.

## Suggested sequence (superseded by [findings](findings.md))

1. Stop linking `~/.local/share` wholesale. Link only owned subdirectories and
   remove the tool data from the working tree. This is useful even without XDG.
2. Bash modules: resolve `BASH_CONFIG_DIR` from `XDG_CONFIG_HOME`, falling back
   to `~/.local/etc/bashrc.d` (#12), and update the tests.
3. git: move to `~/.config/git/`, drop `core.excludesFile`, and merge the
   orphaned `~/.config/git/ignore` rule.
4. Vim and other applications that read `~/.config` natively, one at a time.
5. Decide whether the environment-variable cases are worth it, given that
   GUI-launched applications won't see the variables.
