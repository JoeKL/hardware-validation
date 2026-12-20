# M1 Pro Touch ID with and without existing fingerprints

**Partial on the saved installation.** At 07:04 AEDT on 21 December 2026 the headless 16-inch MacBook Pro (J316s) reported that it restored enrolled fingerprints. This was a read-only status check. Unlock and sudo still need an enrolled finger. [Issue 291](https://github.com/aurora-silicon/hardware-validation/issues/291) also needs a normal package upgrade through Aura b23.

## Saved Fedora 45

System and OS firmware were both 27.2. Linux 7.3.0+ [07adaadd88ab](https://github.com/aurora-silicon/linux/commit/07adaadd88abfb8a267ce1dbe38487df10395319) ran with Aura dev-8785b07e4bf4, U-Boot 2026.07-g5c0d5fe1a222, aurora-sep 1-37 and update-aura 20261124-6.

| Read-only observation | Result |
| --- | --- |
| SEP diagnostics for sensor, restore, matching | attached, restored, usable |
| Kernel journal | Positive device identity count, successful device-view proof and restored enrolment. No matching-unavailable error. |
| aurora-sep-ready | Active and successful, matching usable |
| Boot integrity | Same boot and kernel and Stage 2 hashes, saved entry selected, boot success 1, no next entry, Enforcing, zero failed units |

The identity mirror file was absent. The [b23 trial with the older installed packages](20261221-beta78-gpu-sep.md#touch-id) failed to restore fingerprints. That upgrade gap remains open.

## Earlier boots with empty guest profiles

I compared 22 distinct guest journals with their hardware QA reports, two boots each for 11 payloads. The guests used the saved Aura and U-Boot above. In 20 journals the master record was absent, the user record had no state, the kernel logged matching unavailable, then the sensor reported zero identities and the service reported no fingerprints enrolled. All 20 skipped the identity mirror because the system ESP was unavailable to the helper. Two first-boot journals ended before a restore result. All 22 returns to the saved host had an empty next entry, Enforcing and zero failed units. Some guests had unrelated unit failures.

| Example image | Linux | Boot one | Boot two |
| --- | --- | --- | --- |
| [Fedora KDE 50645910319](https://github.com/aurora-silicon/fedora-aurora/actions/runs/50645910319) | 7.3.0-78.fc45.aurora.aarch64 | Empty | Empty |
| [Fedora Minimal 50642178723](20261221-fedora-minimal-return.md) | 7.3.0-78.fc45.aurora.aarch64 | Incomplete | Empty |
| Arch KDE 50648933077 | 7.3.0-1-83-ARCH | Incomplete | Empty |
| NixOS GNOME 50648578450 | 7.3.0-9e644d8c8d06 | Empty | Empty |

[Linux #7096](https://github.com/aurora-silicon/linux/pull/7096) changes how the driver reports an empty store. These captures predate that change. They do not establish a live fingerprint match or a successful enrolment migration.

## Enrolled profile across a one-shot and return

At 07:13 AEDT the same Fedora 45 installation booted [Linux 5bfad0dfa605](https://github.com/aurora-silicon/linux/commit/5bfad0dfa605894827e469b224fe379cecf05493) with Aura 1.0.0b23. The boot used that kernel's J316s device tree and the original Linux arguments. The installed aurora-sep 1-37 and update-aura 20261124-6 stayed the same on all three boots.

| Boot | Driver restore | Device-view proof | aurora-sep-ready | Failed units |
| --- | --- | --- | --- | --- |
| Saved 07adaadd88ab and dev-8785b07e4bf4 before | restored | yes | active | 0 |
| Trial 5bfad0dfa605 and 1.0.0b23 | refused | no | failed | 1 |
| Saved 07adaadd88ab and dev-8785b07e4bf4 after | restored | yes | active | 0 |

The driver reported the sensor attached and `matching=usable` on all three boots. That flag alone cannot establish restoration. The trial had no positive identity count and did not log a successful restore. The FEX Mesa mount, Docker service and Docker socket remained active. The health check stopped the GPU run before benchmarking.

I checked all seven captured boot menu copies. The original 52,089 bytes were identical throughout. Only the three staged copies had a 618-byte addition. The original file was restored byte for byte, with SHA-256 prefix `fb8d8d7874cf`. The saved entry remained selected. The final return had an empty next entry, no trial marker and enforcing SELinux. The diagnostics and service records on the two saved boots were identical apart from the boot ID. No finger was tested and no enrolment was changed.

This reproduces the [earlier failure](20261221-beta78-gpu-sep.md#touch-id) on a different kernel. The trial changed both Linux and Aura. It did not exercise the upgraded SEP package or isolate which change caused the failure.
