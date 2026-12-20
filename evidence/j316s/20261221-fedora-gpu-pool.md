# J316s GPU command pool stall on firmware 27.2

On 21 December 2026 at 02:03:34 AEDT the M1 Pro GPU reported a lost device during the fourth GL sweep. [Linux #7122](https://github.com/aurora-silicon/linux/issues/7122) tracks this failure and a similar stall on J473.

The saved Fedora 45 boot ran Linux 7.3.0+ [07adaadd88ab](https://github.com/aurora-silicon/linux/commit/07adaadd88abfb8a267ce1dbe38487df10395319), Aura Stage 2 `dev-8785b07e4bf4` and U-Boot `2026.07-g5c0d5fe1a222` on system and OS firmware 27.2. The kernel and Stage 2 image SHA-256 prefixes were `8797f7419806` and `0096324e9263`. The benchmark used legacy aurora DRM 1.0.0 and a temporary Mesa 27.0.0-devel overlay at `64e8a270a70550f285b059c0f15790ddab4cf34b`. This test leaves the packaged Mesa and Beta 1 combination unverified.

## Test and journal

The operator ran gpubench ae90a40 compute.light with verification and timestamps, warming for 250 ms and taking five 200 ms samples at each depth. The issue records the exact order. The first three sweeps completed 30 Vulkan and 30 GL rows successfully, including depth 48 on both APIs each time. The fourth GL sweep reported success at depth 20 and failure at 48. Results printed after device loss cannot establish recovery.

The kernel reported `ETIMEDOUT busy=0x0 unacked=0x0 inflight=0 rendering=0`. All 48 slots were still linked and the cursor matched the record count in every slot. The client reported 293 VM_BIND I/O errors. At 02:04 the system was still reachable, with SELinux enforcing, no failed units, boot success set and an empty next entry.

## Input registration on the same boot

Two read-only sysfs snapshots at 02:04 matched the boot journal. The Apple SPI keyboard, trackpad, Force Click and SMC power/lid devices each had one active event node. The keyboard had two registrations over the boot and one matched the live path. No DART fault appeared. The whole-boot alert check failed with 16 matches including the GPU timeout. Physical input and haptic response need separate testing.
