# J413 graphics checks on 21 December 2026

The M2 Air completed the 624 core tests and 216 supplemental tests on the saved [Fedora 45 kernel](https://github.com/aurora-silicon/linux/commit/9e644d8c8d067413fb42a91ca4613e436794a53e), release 7.3.0-78.fc45.aurora.aarch64, Aura 1.0.0b23, firmware 27.2. The legacy driver reported aurora 1.0.0. An isolated [Mesa overlay](https://github.com/aurora-silicon/mesa/commit/64e8a270a70550f285b059c0f15790ddab4cf34b) rendered on Apple M2 (G14G B0).

| Group | Pass | Unsupported | Warning |
|---|---:|---:|---:|
| GLES core | 127 | 0 | 1 |
| Vulkan core | 458 | 38 | 0 |
| Vulkan timestamps, synchronization and compute | 97 | 4 | 0 |
| EGL context creation, queries and fences | 52 | 63 | 0 |

All 840 statuses matched [J316s by name](../j316s/20261221-cts-offscreen.md). The single compatibility warning was `dEQP-GLES3.functional.rasterization.fbo.rbo_multisample_4.primitives.lines_wide`. The sorted compact JSON case map with one trailing newline has SHA-256 `0f06d1a79445ce115aa1b84d1b9a86c67866824620f862174f2d29717a620174`.

The test user ran Sway and Xwayland with a single virtual output for hidden EGL pbuffers. The GL client identified the pinned Mesa revision. Identical before and after readbacks verified 4096 pixels and 65536 Vulkan bytes. Xwayland logged a disconnect when the private compositor exited after the last group. All eight QPA sessions completed, with exit status zero. Temporary files were removed and the saved boot remained unchanged with SELinux enforcing and no failed units.

This checks the test setup and selected graphics cases. It does not exercise the [known deep queue issue](https://github.com/aurora-silicon/linux/issues/7122), sleep or clocks. See [the previous sleep result](20261218-b1-sweep-b06c27f1.md) and [the separate command pool trial](https://github.com/aurora-silicon/linux/pull/7133#issuecomment-7891606087) for those kernel revisions.
