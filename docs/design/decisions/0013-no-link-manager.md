# 0013: Do not adopt a dotfile link manager

Date: 2026-12-03

Status: accepted.

## Context

Open question D6 asked whether a link manager provides enough benefit to justify
its dependency. The shell initialization investigation surveyed GNU Stow,
Dotbot and chezmoi ([reference survey](../../investigations/2026-11-10-shell-initialization/reference-survey.md#management-tools-mentioned-or-useful-for-contrast),
[option B](../../investigations/2026-11-10-shell-initialization/options.md)).
Issue #14 asked to evaluate Stow specifically.

## Decision

Do not adopt Stow, Dotbot, chezmoi or another link manager. Keep the existing
hand-maintained symlinks into the shared checkout
([decision 0001](0001-preserve-shared-source-workflow.md)) and the `~/.local`
prefix layout ([decision 0012](0012-no-full-xdg-layout.md)).

## Consequences

- Open question D6 is closed as rejected; option B in the investigation is
  not pursued.
- Link creation, conflict handling and reset (D3, D4) remain the
  responsibility of this repository's own scripts or documented manual steps.

## Source

User instruction, 2026-12-03: "Close 14, but also close the open question as
rejected."
