# System state capture

Status: idea, not designed or approved. Recorded 2026-12-03 so the reasoning
survives in the history and moves with the repository.

## Goal

1. **Primary:** be able to return a machine to its state before this
   configuration was installed and the system settings were changed.
2. **Secondary:** see what has changed since the last capture. The captures
   are never committed, so the comparison is current state against the last
   local capture.

This has never been fully achieved. Today `var/backup/` holds a mix of
pre-install originals (`.vimrc`, `osx/system.defaults` from `defaults read`) and
temporary snapshots (`claude*.tgz`, `pai-abandoned-*`) that will be deleted
once they are no longer needed. It is ignored by `.gitignore` except for its
README.

## Where captures belong

- **Not `~/.cache`.** Cache content may be deleted at any time and rebuilt. A
  record of the original state can't be rebuilt.
- **`${XDG_STATE_HOME:-~/.local/state}/dotfiles/` fits best.** XDG state is data
  that persists but is not portable or important enough for `~/.local/share`:
  logs, history, and records of what an application did. The shell
  initialization [requirements](../2026-11-10-shell-initialization/requirements.md#xdg-interpretation)
  already place installer ownership records and backups there.
- This is consistent with [decision 0012](../../design/decisions/0012-no-full-xdg-layout.md).
  Only this repository's own scripts would read the location, so nothing
  depends on environment variables that GUI-launched applications never see.
- Short-lived snapshots such as the current `claude*` and `pai*` archives are
  manual scratch, not part of the baseline. They could live in a separate
  subdirectory or stay out of the scheme entirely.

## Possible approach: a private, local git repository

Make the state directory a git repository that is never pushed, as `etckeeper`
does for `/etc`:

- Commit a **baseline** once, before installing: `defaults read` output, the
  original dotfiles that links replace, and package lists (`brew list`,
  `brew list --cask`, `pipx list`, `uv tool list`).
- **Re-capture** later and commit. `git diff` shows what changed since the last
  capture, and `git log` gives the history. That covers the secondary goal
  without new tooling.
- Restoring needs more than the snapshots: a record of what the installer
  created, replaced or linked. That ownership record is the same problem as
  open questions [D3 and D4](../2026-11-10-shell-initialization/open-questions.md#deployment-and-layout).

## Open questions

- What is captured? Dotfiles that links replace, `defaults` domains, package
  lists, login items, launch agents. Full `defaults read` output is noisy to
  diff; per-domain capture may be better.
- What does "initial state" mean for packages and application data, as opposed
  to managed configuration (D4)?
- Should the captures exclude secrets, given they stay local and unencrypted?
- Is capture triggered manually, by the installer, or both?
- What happens to the existing `var/backup/` content and README once a location
  is chosen?
