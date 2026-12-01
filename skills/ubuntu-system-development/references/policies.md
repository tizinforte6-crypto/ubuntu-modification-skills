# Shared policy

- Supported OS: Ubuntu only; exact release and component versions are mandatory.
- Official sources first: https://documentation.ubuntu.com/ https://gitlab.gnome.org/GNOME/gnome-control-center https://docs.gtk.org/ https://wayland.freedesktop.org/docs/html/ https://networkmanager.dev/docs/ https://systemd.io/
- Disk policy: 10 GiB target reserve, 5 GiB absolute minimum.
- Preserve clean baseline temporarily until modification is confirmed; retain longer only by request.
- Do not treat a successful compile as functional or migration proof.
- Registry paths are absolute; reject relative paths, environment expansion, NUL/control characters, sensitive denylisted areas, and unsafe symlink traversal.
- Read-only validators may parse and check schemas but may not apply, install, modify, delete, use network, or invoke arbitrary shell.
