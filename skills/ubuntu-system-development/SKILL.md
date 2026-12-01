---
name: ubuntu-system-development
description: Route Ubuntu-only development, compatibility, build, application, and rollback tasks through fail-closed gates. Use when a request changes or investigates Ubuntu desktop, services, packages, or source.
---

# Ubuntu system development router

Work only on Ubuntu. Default to `plan`; enter `assisted` or `autonomous` only when the user explicitly requests that mode in the current request. Creating this skill set never applies a system change.

## Intake and gates

1. Identify domain, intent, affected components, implementation phase, and requested mode.
2. Probe the actual Ubuntu release/codename, architecture, and relevant component versions (GNOME, Shell, Mutter, GTK, Wayland/X11, NetworkManager, systemd, Nautilus, terminal, kernel/driver when relevant).
3. Verify exact-version information against official Ubuntu/Canonical, GNOME, GTK, Mutter, Wayland, NetworkManager, and systemd sources. Mark evidence `verified`, `nearby-version`, `unknown`, or `outdated`; stop on `unknown`. Use nearby versions only after explicit consent.
4. Check free space on the target mount before source copies, worktrees, builds, backups, snapshots, or installs. Warn below 10 GiB; block below 5 GiB; recheck immediately before writes.
5. Select the least risky level: settings → user config → user script/extension → user D-Bus/systemd → app → `.deb` → application patch → desktop/network component patch → Mutter/Wayland → kernel/driver. Explain every escalation.
6. Load only the specialist skills needed for the domain and phase. Keep development, build/test, apply, upgrade, and rollback separate.

## Safety contract

`plan` is read-only analysis. `assisted` permits only explicitly scoped low-risk work and requires confirmation at each privileged boundary. `autonomous` requires an explicit request and a declared allow-list; never infer permission for reboot, display manager, NetworkManager, GNOME Shell/Mutter, kernel/driver, package installation, or irreversible/data-loss operations.

Use isolated source/work trees outside system directories, patch series, reproducible build evidence, backup and tested rollback. Never pass arbitrary sudo or shell strings. Unknown compatibility, missing backup, unsafe path, or failed rollback proof is a hard stop.

## Output

Return a plan containing detected versions, official evidence URLs, mode, selected skills, implementation level, disk result, files/packages/services affected, backup/rollback, tests, stop conditions, and unresolved questions.

The modification registry is passive. It is created or updated only after confirmed application against a clean Ubuntu baseline. Settings integration is read-only and version-gated.
