---
name: ubuntu-rollback
description: Plan and verify rollback of Ubuntu modifications after failures or requested reversal.
---

Before apply, capture an integrity-checked backup or snapshot and a manifest. On failure stop further changes, preserve logs/conflicts, restore only with explicit permission, and verify packages, files, services, GNOME session, network, and smoke tests. Do not overwrite user changes silently; rollback success requires observed state, not an exit code.
