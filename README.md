# KISS

A single-repository snapshot of Dylan Araps' public KISS Linux source trees.

All five upstream Git trees are copied under `upstream/`, without rewriting their source files:

- `upstream/kiss/` — KISS package manager.
- `upstream/repo/` — package build recipes and package repositories.
- `upstream/init/` — init framework.
- `upstream/website/` — original site and documentation.
- `upstream/dylan-kiss/` — Dylan Araps' personal KISS package repository.

## Snapshot status

Snapshot date: 2026-12-27.

The five listed upstream source trees are fully copied. The transfer was checked against upstream Git tree metadata: all 1,191 file blobs match their upstream SHA and file mode; 13 symbolic links and 179 executable-file modes are preserved.

No upstream Git history or tags were copied. The original MIT license files and copyright notices remain in place. This repository does not claim authorship of Dylan Araps' original work.

The upstream repositories are historical archived snapshots, not the current KISS Community development branch. Binary GitHub Release assets are separate from Git trees and are indexed, but not embedded in this repository; see `UPSTREAM-RELEASE-ASSETS.md`.

See `UPSTREAM-MANIFEST.md` for commit-level provenance and verification details.
