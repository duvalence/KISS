# Upstream source manifest

This file records the upstream source revisions being collected into this repository.
Original repositories are kept under `upstream/<component>/`; Git history is intentionally
not copied. Each source's original LICENSE and copyright notices must remain intact.

| Component | Source | Branch | Source commit | Commit date | Tree entries | Files | Import status |
|---|---|---|---|---|---:|---:|---|
| kiss | https://github.com/kisslinux/kiss | master | 6b41497cc3dda673e5f92f669305bbe391c21f5f | 2024-04-26 | 22 | 19 | Snapshot present |
| repo | https://github.com/kisslinux/repo | master | 602563a68f03dea73c7fcb827fc6716e8992c2f9 | 2024-04-26 | 969 | 802 | Pending |
| init | https://github.com/kisslinux/init | master | e23ae90ea0360e8125526cacb4efe60c238c2648 | 2021-09-05 | 15 | 9 | Pending |
| website | https://github.com/kisslinux/kisslinux.github.io | master | ff67fd1eb24e049363078170a74690d9c19ff1cd | 2024-04-26 | 339 | 328 | Pending |
| dylan-kiss | https://github.com/dylanaraps/dylan-kiss | master | f550ea9c87957c626749ddb412be22b6f37a84aa | 2020-06-12 | 41 | 33 | Pending |

## File metadata audit

The upstream trees contain no Git submodules. Symbolic links were detected in:
- `repo`: 7 links under `wayland/foot-pgo`, `wayland/sway-no-seat`, and `wayland/sway-tiny`.
- `website`: 2 links under `site/`.
- `dylan-kiss`: 4 links under `mesa/`.

No symbolic links were found in `kiss` or `init`. Git executable modes must be retained (100755). These links are part of package metadata and must be preserved as symlinks, not flattened into text or target content.

All five repositories were confirmed archived on GitHub as of 2026-12-27. This manifest does not claim that the source snapshot is complete until every listed repository is imported and checked.
