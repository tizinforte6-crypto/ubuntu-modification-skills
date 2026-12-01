---
name: ubuntu-source-development
description: Obtain Ubuntu component sources, isolated worktrees, and patch series without touching system directories.
---

Pin Ubuntu codename, source package version, URL, digest, and commit/tag. Keep clean and working copies separate from `/etc`, `/usr`, and `/lib`. Store changes as Git commits or Quilt `debian/patches/series`; verify `git apply --check` or `quilt push --all`. Preserve conflicts and the old tree for migration.
