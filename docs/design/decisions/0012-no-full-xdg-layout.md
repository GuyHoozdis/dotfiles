# 0012: Keep the `~/.local` prefix layout; adopt XDG only selectively

Date: 2026-12-03

Status: accepted.

## Context

The [XDG layout investigation](../../investigations/2026-12-03-xdg-layout/README.md)
compared the current `~/.local` prefix layout with a full XDG Base Directory
layout. A full migration needs one link per application directory, and several
applications would read relocated configuration only through environment
variables set in shell startup. Applications launched from the Dock, Spotlight
or launchd never see those variables.

## Decision

- Do not migrate to a full XDG layout. The `~/.local` prefix layout and the
  repository's `etc/`/`share/` structure stay.
- Same behavior regardless of entry point is a requirement. Configuration must
  not depend on environment variables exported by shell startup to be found.
- Adopt an application's XDG location only when both hold:
  1. the application reads it natively, with no environment variable; and
  2. it removes a file or directory from `~`.
- This is low priority and is done opportunistically, one application at a time.

## Consequences

- Open question D7 is narrowed to applications that meet both criteria.
- `BASH_CONFIG_DIR` stays at `~/.local/etc/bashrc.d` by default. Making it
  configurable (#12) does not require an XDG lookup.
- Fixing the wholesale `~/.local/share` link, which lets tools write into the
  repository, is independent of this decision and still needed.
- Candidates and observations are in the investigation's
  [findings](../../investigations/2026-12-03-xdg-layout/findings.md).

## Source

User statement, 2026-12-03:

> "More links: one per app directory, instead of two directory links" and
> "Settings that depend on environment variables don't reach apps launched from
> the Dock or Spotlight" are damning against XDG in my mind. Especially the
> second. Achieving the same behavior despite different entry points is a very
> attractive feature.
>
> I think that closes the door on a full XDG layout. I'm not opposed to partial
> support. Perhaps where it would reduce the number of config files directly in
> my `~` directory, but this is not a top priority.
