# 0013: Do not adopt GNU Stow

Date: 2026-12-03

Status: accepted.

## Context

Issue #14 asked to evaluate GNU Stow for managing links under `$HOME`. The shell
initialization investigation surveyed it, alongside Dotbot and chezmoi
([reference survey](../../investigations/2026-11-10-shell-initialization/reference-survey.md#management-tools-mentioned-or-useful-for-contrast),
[option B](../../investigations/2026-11-10-shell-initialization/options.md)).

## Decision

Do not adopt GNU Stow.

This decision covers Stow only. Whether another link manager, such as Dotbot or
chezmoi, is worth its dependency remains open question D6.

## Consequences

- Stow is removed from open question D6 and from option B in the
  investigation.
- Until D6 is resolved, links stay hand-maintained in the shared checkout
  ([decision 0001](0001-preserve-shared-source-workflow.md)).

## Source

User instruction, 2026-12-03: "Close 14, but also close the open question as
rejected." Clarified the same day: "I only meant to reject `stow`. I didn't
understand that there were other tools named. Only `stow` is ruled out."
