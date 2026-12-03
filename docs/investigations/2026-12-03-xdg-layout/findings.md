# Findings

Outcome: [decision 0012](../../design/decisions/0012-no-full-xdg-layout.md).
There is no full XDG migration; an application's XDG location is adopted only
where the application reads it natively and doing so removes a file from `~`.

## Why the full layout was rejected

From the [tradeoffs](xdg-tradeoffs.md#cons-of-xdg):

- **More links:** one link per application directory, instead of two
  directory links for `etc/` and `share/`.
- **Environment variables have limited reach:** `IPYTHONDIR`, `INPUTRC` and
  `PYTHONSTARTUP` do not reach applications launched from the Dock, Spotlight
  or launchd. The configuration then depends on how the application was
  started, which violates the same-behavior-at-every-entry-point requirement.
  This was the deciding factor.

## Selective adoption candidates

Both criteria must hold: native XDG support, and a file removed from `~`.
Versions were observed on the primary workstation, 2026-12-03.

| Application | Removes from `~` | Native XDG | Notes |
|-------------|------------------|------------|-------|
| git 2.52 | `.gitconfig`, `.gitignore` | yes: `~/.config/git/config`, `~/.config/git/ignore` | Also requires dropping `core.excludesFile`, which currently shadows the orphaned `~/.config/git/ignore` rule |
| Vim 9.1 (patches 1-1752, `/usr/bin/vim`) | `.vimrc` | yes since 9.1.0327: `~/.config/vim/vimrc`, used only when `~/.vimrc` and `~/.vim/vimrc` are absent (confirmed by `vim --version`) | Weak candidate: `etc/vimrc` is a template, copied and adapted per machine, so moving the copy to `~/.config/vim/vimrc` only relocates a local file |

Not candidates:

| Application | Reason |
|-------------|--------|
| Bash (`.bash_profile`, `.bashrc`, `.bash_logout`) | No XDG support |
| IPython | Needs `IPYTHONDIR` |
| readline (`.inputrc`) | Needs `INPUTRC` |
| Python startup (`etc/pythonrc`) | Needs `PYTHONSTARTUP` |
| editorconfig, pdb, editline | No XDG support |

## Still needed, independent of XDG

- Done 2026-12-03: `~/.local/share` is now a real directory. Only the
  repository-owned `copilot`, `install`, `python` and `rlwrap` are linked into
  it, and the tool data (`claude`, `uv`, `man`, `bash-completion`,
  `game_of_life`) was moved out of the working tree
  ([current layout, problem 1](current-layout.md#problems)).
- Remove the leftover `~/.config/bash/login.debug`.
- #12: make `BASH_CONFIG_DIR` configurable, keeping `~/.local/etc/bashrc.d` as
  the default. An XDG-first lookup is no longer a goal.
