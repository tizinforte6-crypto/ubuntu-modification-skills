---
name: ubuntu-compatibility
description: Verify Ubuntu and component versions, official API evidence, and compatibility status before any Ubuntu modification.
---
Detect release/codename/architecture and relevant package versions. Check exact release notes and API documentation from official sources. Record URL, checked date, version, and status (`verified`, `nearby-version`, `unknown`, `outdated`). Stop on unknown; nearby-version is advisory until the user explicitly permits continuation. Do not infer GNOME or Wayland APIs from another release.
