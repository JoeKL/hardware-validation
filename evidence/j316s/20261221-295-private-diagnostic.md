# J316s accelerated private X11 on 21 December 2026

**All 840 cases completed with zero failures on both drivers.** The two original PBO failures passed. The [previous desktop failure](20261221-48a30421-gpu.md) remains a separate limitation of the installed graphics stack tracked in [#295](https://github.com/aurora-silicon/hardware-validation/issues/295).

The M1 Pro G13S C0 ran firmware 27.2 on Fedora 45, Aura dev-8785b07e4bf4 and the matching J316s DTB. The diagnostic boot used [48a304216538ff311a2cb7ccce77f8049003ade1](https://github.com/aurora-silicon/linux/commit/48a304216538ff311a2cb7ccce77f8049003ade1) from [build 50682570162](https://github.com/aurora-silicon/linux/actions/runs/50682570162) with [#7150](https://github.com/aurora-silicon/linux/pull/7150). Its staged image and live kernel notes matched the earlier diagnostic, which also passed 1,500 ordered PBO cases. The independent [saved control](20261221-private-cts.md) used 07adaadd88ab and legacy DRM 1.0.0. This checks compatibility across different kernels.

Both runs used [Mesa 64e8a270](https://github.com/aurora-silicon/mesa/commit/64e8a270a70550f285b059c0f15790ddab4cf34b) and the same isolated Sway and Xwayland environment. The diagnostic reported one headless output, accelerated GLX on Apple M1 Pro, aurora-agx 3.3.0 and Tier 3 firmware 27.2. The GL and Vulkan library hashes matched the control. Each run verified 4,096 pixels and 65,536 bytes before and after. The original desktop used system Mesa 26.3.0-46, which [lacks the aurora-agx alias](https://github.com/aurora-silicon/hardware-validation/issues/295#issuecomment-7896373280). No system packages changed in this check.

| Ordered group | Saved passes | Trial passes | Trial unsupported | Warnings | Failures |
|---|---:|---:|---:|---:|---:|
| GLES core | 127 | 127 | 0 | 1 | 0 |
| Vulkan core | 458 | 458 | 38 | 0 | 0 |
| Vulkan timestamp, synchronization and compute | 97 | 101 | 0 | 0 | 0 |
| EGL create | 7 | 7 | 15 | 0 | 0 |
| EGL query | 17 | 17 | 48 | 0 | 0 |
| EGL sync | 28 | 28 | 0 | 0 | 0 |
| Total | 734 | 738 | 101 | 1 | 0 |

Raw QPAs matched in name, order and release. All 624 core and 115 EGL outcomes matched, including the 22 EGL cases that had failed initialization. Four formerly unsupported Vulkan cases passed, covering binary and timeline semaphores, concurrent compute and secondary compute-only queues. Both PBO clears at positions 80 and 90 passed in their original 128-case group. The isolated compositor reported a broken pipe at shutdown after the final EGL group. All sessions terminated and final readback matched.

## Separate Vulkan diagnostic

[gpubench #93](https://github.com/aurora-silicon/gpubench/pull/93) at b7c2c2028f2fa0ff0b589d2fe5c4e3e90a4fc78c ran after CTS with the same Mesa overlay. ARM64 executable SHA256 was 0c4fecb6a4e9d042599b42ed17bada7efc408657551457ae306a7f6b838ba83f. Both concurrent.cr modes passed at depth four with 150 ms warmup and three 150 ms samples per stream. Heavy two-queue overlap was 1.3438×. Its ALU verification passed the 0.001 tolerance with combined CRC dd0a683d against 68218125. Light one-queue interleave measured 147.0588 µs per submission with exact CRC 89f6e502. Both exited zero with empty stderr and matching hardware readbacks. These results are separate from Kit 6R.

No command pool stall, GPU timeout, device loss or failed service. The workload and trial files were removed. The saved kernel, initramfs, firmware loader and both GRUB files matched on return. SELinux enforcing, no next entry, fingerprint matching usable, Docker and FEX active.
