# XDG layout investigation

Should the `~/.local` prefix layout, with its hardcoded `BASH_CONFIG_DIR`, be
replaced by an XDG Base Directory layout?

- [Current layout and observed problems](current-layout.md)
- [What an XDG migration would involve, and its tradeoffs](xdg-tradeoffs.md)

Related:

- Issue #12: make `BASH_CONFIG_DIR` configurable, looking to XDG first. This
  covers only the Bash modules.
- [Decision 0001](../../design/decisions/0001-preserve-shared-source-workflow.md):
  XDG adoption must preserve the `cddotfiles` and symlink editing workflow.
- [Shell initialization requirements, "XDG interpretation"](../2026-11-10-shell-initialization/requirements.md#xdg-interpretation)
- [Open question D7](../2026-11-10-shell-initialization/open-questions.md#deployment-and-layout):
  which applications actually support XDG destinations.
- [Option A, evolve the existing symlink workflow](../2026-11-10-shell-initialization/options.md)

Status: exploratory, observed on the primary macOS workstation on 2026-12-03.
No ticket, decision or layout change has been approved.

## Summary

The most urgent problem is not XDG itself. `~/.local/share` is symlinked
wholesale into the repository, so tools that write to `XDG_DATA_HOME` (uv's
Python installs and tools, for example) write into the working tree. Fix that
independently, then migrate gradually: Bash modules first (#12), then git, then
other applications that read `~/.config` natively.
