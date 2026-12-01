---
name: ubuntu-build-test
description: Build and test Ubuntu changes and test .deb artifacts in isolated environments.
---

Check disk space first. Prefer rootless/fakeroot and disposable VM/container for maintainer scripts. In `plan`, do not install artifacts. Record build dependencies, `.dsc/.changes/.buildinfo`, architecture, lint results, logs, smoke tests, functional tests, and reproducibility evidence. Compilation alone is insufficient.
