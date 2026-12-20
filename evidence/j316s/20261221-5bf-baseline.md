# J316s baseline on 21 December 2026

The M1 Pro completed the Asahi side of a driver comparison. The [kernel build](https://github.com/aurora-silicon/cloud-build/actions/runs/50654006074) used [Linux 5bfad0df](https://github.com/aurora-silicon/linux/commit/5bfad0dfa605894827e469b224fe379cecf05493). This trial retained the saved Aura dev-8785b07e4bf4 and U-Boot with the kernel's own J316s DTB, firmware 27.2 and [Mesa 64e8a270](https://github.com/aurora-silicon/mesa/commit/64e8a270a70550f285b059c0f15790ddab4cf34b) on Fedora 45. DRM reported aurora 1.0.0. No Aurora ratio yet.

| Group | Result |
|---|---|
| gpubench Vulkan | 38 scored rows and 6 queue capability skips in each of three runs |
| gpubench GL, stress and desktop-frame | 14 GL, 1 tiler stress and 3 desktop rows in each run |
| glmark2 offscreen 1920×1080 | 2327, 2297, 2336 |
| vkmark headless 1920×1080 | 2146, 2034, 2055 |
| GLES core | 127 pass, one compatibility warning on multisampled wide lines |
| Vulkan core | 458 pass, 38 unsupported |
| Additional Vulkan | 97 pass, 4 unsupported |
| EGL | 52 pass, 63 unsupported |

All 840 named results matched the [saved pilot](20261221-cts-offscreen.md). GL and Vulkan verified 4,096 pixels and 65,536 bytes respectively. No GPU fault, recovery, timeout, failed unit or SELinux denial was observed. The FEX mount and Docker stayed active. The trial reported restored enrollment. The saved 7.3.0+ return verified original boot configuration bytes, no pending entry, SELinux enforcing, zero failed units and restored enrollment.

A prior attempt on b23 stopped at [the fingerprint service failure](https://github.com/aurora-silicon/hardware-validation/issues/291#issuecomment-7893781704) before workload preparation. This baseline gives no b23 qualification, clock policy measurement or sleep result.
