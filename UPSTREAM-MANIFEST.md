# Upstream source manifest

Snapshot date: 2026-12-27

This repository contains a file-level snapshot of the five listed public default-branch Git trees. Git commit history and tags are intentionally not copied. Source files are kept under `upstream/<component>/`; the original LICENSE and copyright notices are retained unchanged.

## Source inventory

| Component | Source repository | Branch | Source commit | Commit date (UTC) | Tree entries | Files | Symlinks | Executable files | Status |
|---|---|---|---|---|---:|---:|---:|---:|---|
| kiss | [kisslinux/kiss](https://github.com/kisslinux/kiss) | master | `6b41497cc3dda673e5f92f669305bbe391c21f5f` | 2024-04-26 13:50:07 | 22 | 19 | 0 | 15 | Complete |
| repo | [kisslinux/repo](https://github.com/kisslinux/repo) | master | `602563a68f03dea73c7fcb827fc6716e8992c2f9` | 2024-04-26 13:54:26 | 969 | 802 | 7 | 155 | Complete |
| init | [kisslinux/init](https://github.com/kisslinux/init) | master | `e23ae90ea0360e8125526cacb4efe60c238c2648` | 2021-09-05 10:48:57 | 15 | 9 | 0 | 2 | Complete |
| website | [kisslinux/kisslinux.github.io](https://github.com/kisslinux/kisslinux.github.io) | master | `ff67fd1eb24e049363078170a74690d9c19ff1cd` | 2024-04-26 14:02:22 | 339 | 328 | 2 | 1 | Complete |
| dylan-kiss | [dylanaraps/dylan-kiss](https://github.com/dylanaraps/dylan-kiss) | master | `f550ea9c87957c626749ddb412be22b6f37a84aa` | 2020-06-12 10:56:55 | 41 | 33 | 4 | 6 | Complete |
| **Total** | | | | | **1,386** | **1,191** | **13** | **179** | **Complete** |

Tree entries include directory objects; file counts include symbolic-link blobs. The total includes 195 directory entries.

## Integrity verification

The destination tree was compared to all five upstream Git trees by path, blob SHA, and Git mode:

- Files checked: 1,191.
- Blob SHA matches: 1,191.
- File-mode matches: 1,191.
- Mismatches: 0.
- Symbolic links retained as mode `120000`: 13.
- Executable regular files retained as mode `100755`: 179.
- Git submodules: none found in the five source trees.

The exact original paths, including dotfiles and nested package files, are preserved beneath their respective `upstream/` directories.

## Licensing and attribution

All five source repositories use MIT licensing. Their original LICENSE files and Dylan Araps copyright notices are preserved unchanged in the corresponding upstream directories. No copyright claim over upstream code is added by this snapshot.

## Scope exclusions

This is a file-tree snapshot, not a mirror of upstream Git object databases. Original commit history, tags, branches, Issues, Pull Requests, and GitHub Releases are not recreated as native objects in this repository.

Release assets attached to `kisslinux/repo` are binary artifacts outside its Git tree. The 143 attached assets from its 58 releases are catalogued in [UPSTREAM-RELEASE-ASSETS.md](UPSTREAM-RELEASE-ASSETS.md); they are not stored as blobs in this repository. The other original repositories have no attached release assets in the inventories checked.

The public KISS Community continues development separately. This repository preserves the Dylan Araps GitHub archive snapshot and does not represent the community's current source branch.

## Destination

- Repository: https://github.com/duvalence/KISS
- Destination branch: `main`
- Snapshot source files: `upstream/`
