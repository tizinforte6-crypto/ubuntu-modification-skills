---
name: ubuntu-system-operations
description: Apply explicitly approved Ubuntu packages, configuration, services, and user changes with bounded privileges.
---

Only operate in explicitly requested `assisted` or `autonomous` mode. Use a declared allow-list, dry-run, backup, narrow helper/polkit action, audit log, and immediate verification. Never execute arbitrary sudo or shell strings. Require separate confirmation for package installation, network, display manager, GNOME Shell/Mutter, reboot, kernel/driver, or irreversible actions.
