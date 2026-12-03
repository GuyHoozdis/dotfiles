# Decisions

- [0001: Preserve the shared-source editing workflow](0001-preserve-shared-source-workflow.md)
- [0002: Preserve active project environment precedence](0002-preserve-active-project-precedence.md)
- [0003: Preserve caller-prepended PATH overrides](0003-preserve-caller-path-overrides.md)
- [0004: Default PATH ordering](0004-default-path-ordering.md)
- [0005: Guest-native shell tests with local Tart orchestration](0005-guest-native-shell-tests.md)
- [0006: Deduplicate system-provided PATH entries](0006-deduplicate-system-path-entries.md)
- [0007: Split per-shell startup into `.bashrc` behind a `.bash_profile` entrypoint](0007-split-bashrc-from-bash-profile.md)
- [0008: Separate Bash and dotfiles suites over shared scenarios](0008-separate-bash-and-dotfiles-suites-over-shared-scenarios.md)
- [0009: Snapshot-backed login PATH reconstruction](0009-snapshot-backed-path-reconstruction.md)
- [0010: iTerm2-owned agent notifications and completion bells](0010-iterm-owned-agent-notifications.md)
- [0011: Separate agent attention events from status coalescing](0011-separate-agent-attention-from-status-coalescing.md)
- [0012: Keep the `~/.local` prefix layout; adopt XDG only selectively](0012-no-full-xdg-layout.md)
- [0013: Do not adopt a dotfile link manager](0013-no-link-manager.md)

Unresolved choices remain in the
[investigation](../../investigations/2026-11-10-shell-initialization/open-questions.md).
