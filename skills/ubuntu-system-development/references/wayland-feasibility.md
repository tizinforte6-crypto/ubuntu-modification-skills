# Symbol-background feasibility gate

The symbol-background example is a design case, not an implementation promise. On Wayland, desktop-level composition is a compositor/shell concern. Before selecting a patch or compositor integration, establish the exact Ubuntu, GNOME Shell, Mutter, GTK, session, display, scaling, and monitor versions and verify official APIs.

Prove that lower-risk settings, extension, user service, or application approaches cannot provide a surface behind windows, panels, and icons. Measure update rate, GPU load, VRAM, RAM, latency, multi-monitor behavior, and session recovery. Treat the targets (<5% integrated GPU, ≤1 MiB VRAM, ≤2 MiB RAM) as measurable goals, not guarantees. Unknown compatibility is a hard stop.
