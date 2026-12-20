# J316s graphics control on 21 December 2026

All 840 outcomes on the saved M1 Pro matched the [Asahi baseline](20261221-5bf-baseline.md) case by case in the same order. The private X11 display completed all 115 EGL cases, including the 93 that the [48a30421 desktop diagnostic](20261221-48a30421-gpu.md) could not reach. The desktop failure on the other driver remains open in [#295](https://github.com/aurora-silicon/hardware-validation/issues/295).

## What ran

The [saved Fedora 45 installation](20261221-fedora-saved-return.md) ran firmware 27.2, Linux 7.3.0+ [07adaadd88ab](https://github.com/aurora-silicon/linux/commit/07adaadd88abfb8a267ce1dbe38487df10395319), Aura dev-8785b07e4bf4 and U-Boot 5c0d5fe1a222. The bound render device reported aurora 1.0.0. The boot and default kernel command line stayed unchanged.

A temporary unprivileged Sway 1.12 session with wlroots 0.20.2 ran Xwayland on a single headless output. Both the compositor and clients used the same [Mesa 64e8a270](https://github.com/aurora-silicon/mesa/commit/64e8a270a70550f285b059c0f15790ddab4cf34b) overlay. The session used extracted Fedora 45 packages with verified signatures. It left the desktop and installed packages alone. GLX reported acceleration on Apple M1 Pro (G13S C0). GL and Vulkan readbacks verified 4,096 pixels and 65,536 bytes on that renderer both before and after the suite.

## Ordered results

| Group | Pass | Unsupported | Compatibility warning | Failure |
| --- | ---: | ---: | ---: | ---: |
| GLES core | 127 | 0 | 1 | 0 |
| Vulkan core | 458 | 38 | 0 | 0 |
| Vulkan compute | 79 | 2 | 0 | 0 |
| Vulkan sync | 10 | 2 | 0 | 0 |
| Vulkan timestamp | 8 | 0 | 0 | 0 |
| EGL create | 7 | 15 | 0 | 0 |
| EGL query | 17 | 48 | 0 | 0 |
| EGL sync | 28 | 0 | 0 | 0 |
| **Total** | **734** | **105** | **1** | **0** |

PBO cases 80, 88 and 90 passed. No group reported an EGL initialization or DRI3 device error. Sway reported a missing background helper, XKB logged keymap warnings and Xwayland logged a broken pipe on teardown after the last group. The runner exited successfully, removed its working directory and found no new GPU fault. The saved entry remained successful with no pending entry, SELinux enforcing and zero failed units.

The saved control changes the display path while retaining the default GPU driver. It gives no result for the private display on aurora-agx, the installed desktop on that driver, or the separate command-pool stress test.
