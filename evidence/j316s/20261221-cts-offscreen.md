# J316s offscreen graphics checks on 21 December 2026

The [command pool fix trial](https://github.com/aurora-silicon/linux/pull/7126#issuecomment-7889973377) on 59645a82396a remains the evidence for the working GPU row. That one-shot tested 80 GL and Vulkan rows including wake. The saved system and Beta -78 lack that fix. The saved system still has the [known deep queue failure](https://github.com/aurora-silicon/linux/issues/7122).

## Saved system at 05:21 AEDT

This separate check tested the offscreen tools on the [saved kernel](https://github.com/aurora-silicon/linux/commit/07adaadd88abfb8a267ce1dbe38487df10395319) with firmware 27.2 and an isolated [Mesa overlay](https://github.com/aurora-silicon/mesa/commit/64e8a270a70550f285b059c0f15790ddab4cf34b). The legacy driver reported aurora 1.0.0 and both APIs reported Apple M1 Pro (G13S C0). Before and after the run, hardware readback verified 4096 GL pixels and 65536 Vulkan bytes. No GPU clock, throughput, packaged upgrade or driver comparison is inferred.

| Cases | Pass | Unsupported | Compatibility warning |
|---|---:|---:|---:|
| GLES core | 127 | 0 | 1 |
| Vulkan core | 458 | 38 | 0 |
| Vulkan timestamp | 8 | 0 | 0 |
| Vulkan sync | 10 | 2 | 0 |
| Vulkan compute | 79 | 2 | 0 |
| EGL context creation | 7 | 15 | 0 |
| EGL context query | 17 | 48 | 0 |
| EGL fence sync | 28 | 0 | 0 |
| **Total** | **734** | **105** | **1** |

The 624 core statuses matched earlier saved J316s and J473 captures by case name. The warning was `dEQP-GLES3.functional.rasterization.fbo.rbo_multisample_4.primitives.lines_wide`. The X11 EGL runner used hidden pbuffers in the desktop session. Its 115 statuses matched the 23 November J316s sweep. All 840 names were distinct. The sorted compact JSON case-to-status map with one trailing newline has SHA-256 `0f06d1a79445ce115aa1b84d1b9a86c67866824620f862174f2d29717a620174`.

The machine remained on the saved Fedora boot, with unchanged boot configuration, no pending entry, SELinux enforcing and no failed system units. Temporary files were removed.
