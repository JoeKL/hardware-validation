# M1 Pro Touch ID with and without existing fingerprints

**Enrolled restore passed on the b23 retest.** The same b23 boot image that refused the enrolled state on SEP 1-37 restored it on 1-40 with a verified EFI partition mirror. The saved boot also restored it after the trial. This headless M1 Pro still needs a finger for unlock and sudo. [Issue 291](https://github.com/aurora-silicon/hardware-validation/issues/291) also covers the normal update-aura upgrade path.

## Saved Fedora 45

A read-only check at 07:04 AEDT on 21 December 2026 found system and OS firmware both at 27.2. Linux 7.3.0+ [07adaadd88ab](https://github.com/aurora-silicon/linux/commit/07adaadd88abfb8a267ce1dbe38487df10395319) ran with Aura dev-8785b07e4bf4, U-Boot 2026.07-g5c0d5fe1a222, aurora-sep 1-37 and update-aura 20261124-6.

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

## Same kernel with two boot payloads

At 07:20 AEDT the GPU team repeated the trial with the saved Aura and U-Boot versions. The enrolled fingerprints restored. I compared the two trial records on the same installation. Both used Linux 5bfad0dfa605, aurora-sep 1-37, update-aura 20261124-6 and firmware 27.2. The kernel image, initramfs, J316s device tree and GRUB menu had matching SHA-256 prefixes of `998297aa1aee`, `f21074f03b67`, `9c2dfb1dda00` and `6eed71fa18d0`, respectively. The intervening saved boot restored the enrolment.

| Aura | U-Boot SHA-256 prefix | Driver restore | Positive identity count and device proof | Failed units |
| --- | --- | --- | --- | --- |
| 1.0.0b23 | 5395809bf8028d0d | refused | no | 1 |
| dev-8785b07e4bf4 | 34df061ce229c79a | restored | yes | 0 |

Both trial boots had SELinux enforcing, an empty next entry and the original saved entry. Both reported the sensor attached and matching usable. The difference in restore occurred with identical Linux and initramfs images. Aura and U-Boot varied together, so these trials cannot distinguish their individual effects.

On the saved host the driver reported an explicit identity source and the EFI partition lacked the identity mirror. The signed [Fedora 45 Testing packages](https://github.com/aurora-silicon/fedora-aurora/releases/tag/testing-f45-20261220.1) for aurora-sep 1-40 and its SELinux policy were checked offline. The upgrade starts the mirror service when the driver diagnostic is present. Neither of these trials changed the installed packages. The next step tested the upgrade on the saved boot.

## Fedora 45 package upgrade

At 07:51 AEDT, after returning to the saved system, I upgraded only aurora-sep and aurora-sep-selinux from 1-37 to 1-40. The GPU run had already ended with enrolled restore working, no failed units and an unchanged saved menu. The RPM test transaction succeeded. I checked all 51 distinct paths from the old and new packages against the installed triggers. None matched the update-aura or GRUB EFI triggers. Both RPM signatures verified on the Mac. The packages came from [Fedora 45 Testing 20261220.1](https://github.com/aurora-silicon/fedora-aurora/releases/tag/testing-f45-20261220.1).

The driver reported an explicit identity before and after the upgrade. The mirror was absent before the transaction. The packaged mirror service exited successfully, and the new file on the mounted ESP matched the expected identity by SHA-256. I verified that the partition matched the device tree. No identity values were logged. The installed update-aura stayed at 20261124-6. The saved kernel, initramfs, boot image, GRUB configuration and custom menu all matched their pre-upgrade hashes. No reboot or finger test took place during this step.

## Matched b23 retest and saved return

At 07:55 AEDT I repeated the original b23 one-shot. I verified the exact boot image (`babb8bc6d537`), kernel, initramfs, tree and all seven boot menu captures against the failed run. All matched. The installed SEP pair was now 1-40. The hash of the new EFI mirror matched the explicit kernel identity before the trial, on b23 and after returning to the saved boot.

| Fedora 45 boot, firmware 27.2 | SEP packages | Restore | Device proof | Failed units |
| --- | --- | --- | --- | --- |
| 07:13 Linux 5bfad0dfa605, Aura 1.0.0b23 | 1-37 | refused | absent | 1 |
| Saved Linux 07adaadd88ab, Aura dev-8785b07e4bf4 before reboot | 1-40 | restored | passed | 0 |
| 07:55 Linux 5bfad0dfa605, Aura 1.0.0b23 | 1-40 | restored | passed | 0 |
| 07:56 saved Linux 07adaadd88ab, Aura dev-8785b07e4bf4 | 1-40 | restored | passed | 0 |

On each of the last three boots, the master, owner and user LOAD_CATACOMB calls all returned status 0. The kernel reported three restored identities and a device count of three on each boot. The initial check had expected two based on an earlier count of enrolled fingers. The table compares the same driver counters across boots. It makes no claim about the number of distinct fingers. On b23 the xARM counters showed 11 requests and zero refusals. The sensor attached, matching was usable and aurora-sep-ready succeeded. FEX and Docker remained active.

I removed the one-shot entry on return. The saved boot image, kernel, initramfs and both GRUB files matched the original bytes. SELinux was enforcing, boot success was set, and no trial marker or next entry remained.

This resolves the reproduced restore failure for the tested package pair and b23 image. The saved default stayed on the original Aura. This one-shot did not test a permanent bootloader upgrade or the newer [update-aura guard](https://github.com/aurora-silicon/fedora-aurora/pull/911). No fingerprint was enrolled, deleted or presented.

## Debian testing guests on 21 December

These fresh roots booted on the same J316s with firmware 27.2, Linux 7.3.0-10-aurora, Aura dev-8785b07e4bf4 and U-Boot 5c0d5fe1a222. I compared each guest journal with the matching first-boot report and checked the production return after each boot.

| Debian image | First boot | Second boot | Production returns |
| --- | --- | --- | --- |
| [KDE 50673156295](https://github.com/aurora-silicon/debian-aurora/actions/runs/50673156295) | 12.64 s | 10.10 s | 2/2 passed |
| [GNOME 50673159439](https://github.com/aurora-silicon/debian-aurora/actions/runs/50673159439) | 24.61 s | 22.09 s | 2/2 passed |
| [Minimal 50673162625](https://github.com/aurora-silicon/debian-aurora/actions/runs/50673162625) | 11.62 s | 10.12 s | 2/2 passed |

All six boots logged a zero device count, no fingerprint enrolled and the older matching-unavailable error. These images predate the diagnostic change. They cannot establish its behavior on a fresh install or validate the [new Debian updater](https://github.com/aurora-silicon/debian-aurora/pull/277).

## Linux 066102479ff6 enrolled control

[Result on Linux #7096](https://github.com/aurora-silicon/linux/pull/7096#issuecomment-7895332272). On Fedora 45 with aurora-sep 1-40, I booted the [PR kernel](https://github.com/aurora-silicon/linux/actions/runs/50673224831) once with its J316s device tree. The saved Aura and U-Boot versions and kernel arguments stayed the same. I matched the running kernel notes to the built image and checked the image and SEP module hashes.

| Boot | Linux | Identities restored / device count | Matching | Failed units |
| --- | --- | --- | --- | --- |
| Saved before | 07adaadd88ab | 3 / 3 | Usable | 0 |
| Trial | 066102479ff6 | 3 / 3 | Usable | 0 |
| Saved return | 07adaadd88ab | 3 / 3 | Usable | 0 |

On all three boots, master, owner and user loads returned status 0. The sensor attached, device proof passed and the readiness service succeeded. Neither the empty-store diagnostic nor the matching-unavailable error appeared. The saved kernel, initramfs, menu and boot image matched the originals. The next entry was empty and SELinux was enforcing.

The existing enrolment was left intact. The empty case still needs this kernel on a fresh root. This result covers automatic restoration. The normal packaged upgrade, a finger unlock and sudo still need confirmation.

## Deep sleep and Touch ID on 066102479ff6

A second supervised boot of [Linux 066102479ff6](https://github.com/aurora-silicon/linux/commit/066102479ff6503f6c779d02cfe38666f50804d2) used the matching J316s device tree, firmware 27.2, saved Aura dev-8785b07e4bf4, U-Boot 5c0d5fe1a222 and unchanged kernel arguments. The [logging change has merged](https://github.com/aurora-silicon/linux/commit/7634b4fc2ac29e696a01cec9d942a814d0f122f4).

On 21 December 2026 at 09:42:11 AEDT, I ran `rtcwake -d rtc1 -m mem -s 15` once with deep selected and the Apple PMU RTC at rtc1. It returned at 09:42:27 with the same boot ID. Successful suspends rose from zero to one. Failures stayed at zero.

```text
PM: suspend entry (deep)
apple-sleep 28e080000.sleep-controller: back from sleep, boot object resumes 0 -> 1
PM: suspend exit
```

The cold boot restored three identities and confirmed three on the device. After wake the live SEP diagnostics reported restored state, usable matching and an attached sensor. The journal contained no new identity count after suspend. No finger was presented. The readiness service, FEX mount and Docker remained active. There were no failed units.

The saved Fedora 45 kernel 07adaadd88ab returned with all three identities restored, SELinux enforcing, zero failed units, boot success set and the next entry empty. The saved boot image, kernel, initramfs and boot menus matched their original hashes. The deep result applies to the trial kernel. [Earlier graphics checks after wake](https://github.com/aurora-silicon/linux/pull/7126#issuecomment-7889973377) used a different kernel and Aura.
