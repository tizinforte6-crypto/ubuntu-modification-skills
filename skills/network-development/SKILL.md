---
name: network-development
description: Develop Ubuntu NetworkManager, nmcli, netplan, DNS, VPN, Wi-Fi, Ethernet, and profile changes.
---

Record NetworkManager/netplan versions and connection state. In `plan`, use read-only inspection only. Network changes require explicit mode, backup/export, bounded commands, connectivity checks, and a tested rollback path; never infer permission from a request to inspect.
