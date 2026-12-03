# XDG layout investigation

Should the `~/.local` prefix layout, with its hardcoded `BASH_CONFIG_DIR`, be
replaced by an XDG Base Directory layout?

- [Current layout and observed problems](current-layout.md)
- [What an XDG migration would involve, and its tradeoffs](xdg-tradeoffs.md)
- [Findings and selective-adoption candidates](findings.md)
- [Decision 0012](../../design/decisions/0012-no-full-xdg-layout.md)

Related:

- Issue #12: make `BASH_CONFIG_DIR` configurable, looking to XDG first. This
  covers only the Bash modules.
- [Decision 0001](../../design/decisions/0001-preserve-shared-source-workflow.md):
  XDG adoption must preserve the `cddotfiles` and symlink editing workflow.
- [Shell initialization requirements, "XDG interpretation"](../2026-11-10-shell-initialization/requirements.md#xdg-interpretation)
- [Open question D7](../2026-11-10-shell-initialization/open-questions.md#deployment-and-layout):
  which applications actually support XDG destinations.
- [Option A, evolve the existing symlink workflow](../2026-11-10-shell-initialization/options.md)

Status: concluded 2026-12-03. A full XDG layout was rejected; an application's
XDG location is adopted only where the application reads it natively and doing
so removes a file from `~`
([decision 0012](../../design/decisions/0012-no-full-xdg-layout.md)). This is
low priority.

## Summary

A full migration needs one link per application, and several applications would
find relocated configuration only through environment variables that
GUI-launched applications never see. Same behavior at every entry point
outweighs a tidier layout. Separately, `~/.local/share` is symlinked wholesale
into the repository, so tools that write to `XDG_DATA_HOME` (uv's Python
installs and tools, for example) write into the working tree. That still needs
fixing, independent of XDG. See [findings](findings.md).
