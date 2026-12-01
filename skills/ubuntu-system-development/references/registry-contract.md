# Passive modification registry contract

The future runtime location is `/var/lib/ubuntu-modifications/registry/` with `registry.json`, `check-state.json`, and `modifications/*.json`. Skills only describe this contract; creating the directory is an apply-time operation and is forbidden while creating this skill set.

`registry.json` links display names and absolute descriptor paths. A descriptor records `name`, `description`, optional `sections`, and absolute `created_files`, `modified_files`, and `deleted_files`, classified against clean standard Ubuntu only. Entries are created or updated only after confirmed application. Missing or corrupt descriptors remain visible as warnings.

The read-only Settings adapter displays current entries and the last check result. The exact button `Проверить файлы модификации` explicitly starts a checker. It checks only existence of absolute paths from `created_files` and `modified_files`; it never checks `deleted_files`, descriptor/index existence, contents, versions, compatibility, or functionality. Each run replaces warnings in `check-state.json`; no watcher, auto-run, repair, deletion, or apply is allowed.

Because absolute paths can expose or reach sensitive data, implementations must reject unsafe prefixes, control characters, traversal, and unsafe symlink behavior according to the target Ubuntu security model. Ownership, permissions, atomic writes, locking, and any helper API must be verified for the exact release before implementation.
