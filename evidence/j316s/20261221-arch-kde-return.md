# J316s saved Fedora returns after Arch KDE

On 21 December 2026, the headless 16-inch M1 Pro running firmware 27.2 booted [Arch KDE 50648933077](https://github.com/aurora-silicon/alarm-aurora/releases/tag/payload-arch-kde-50648933077) twice through the [first-boot QA harness](https://github.com/aurora-silicon/aurora-platform/pull/131). The default remained the installed Fedora 45 system. Each one-shot used a copy of the saved Stage 2 and the Arch kernel and root. Both kernel logs identified Aura `dev-8785b07e4bf4` and U-Boot `2026.07-g5c0d5fe1a222`.

| Observation | First boot | Second boot |
| --- | --- | --- |
| QA time | 12.37 s | 9.74 s |
| Failed units | 0 | 0 |
| aurora-lib-guard.service | Completed before cleanup | Completed before cleanup |
| Installation ID rebuild at capture | Running | Running |
| Watchdog triggered | No | No |
| Trial marker on saved return | Spent | Spent |
| Saved Stage 2 | Unchanged | Unchanged |
| Saved SELinux and failed units | Enforcing, 0 | Enforcing, 0 |

## Guard and rebuild

Both boots ran `7.3.0-1-83-ARCH` with 16 KiB pages. The kernel matched the [signed testing feed](https://github.com/aurora-silicon/alarm-aurora/releases/tag/testing-20261220.7) at SHA-256 prefix `e29527210e68`. The [guard fix](https://github.com/aurora-silicon/alarm-aurora/pull/869) from aurora-boot 41 matched `2f56a59d0d0d`. Both journals showed successful guard completion without SIGTERM. Earlier Arch GNOME 50632430828 boots on this Mac had failed twice at the older guard.

The second boot used the same initramfs bytes as the first, prefix `450e97ef1e60`. The QA overlay appended to each image contained no guard replacement. Both reports had `ids_changed_pending=true` and both unit lists showed `aurora-initrd-ids.service` running. Completion of the deferred rebuild and a subsequent boot of that rebuilt image remain unverified.

## Saved reboot result

The pre-test system and both returns had three distinct boot IDs. After cleanup a separate check matched the second return to Linux `07adaadd88ab` (`7.3.0+`). Boot success was 1, the saved entry was `aurora-ref-7.3.0+`, the next entry was empty and no trial marker remained. Kernel, Stage 2 and GRUB custom configuration SHA-256 prefixes remained `8797f7419806`, `0096324e9263` and `fb8d8d7874cf`, as in the [Fedora Minimal return](20261221-fedora-minimal-return.md). The saved readiness service reported restored enrollment. Finger matching and speaker playback were outside this test.
