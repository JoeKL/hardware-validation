# J316s Omarchy startup and saved Fedora returns

On 21 December 2026, the headless 16-inch M1 Pro on firmware 27.2 reached text setup twice with [Omarchy 50652176328](https://github.com/aurora-silicon/omarchy-aurora/actions/runs/50652176328). On the same machine, both boots of [50611240668](https://github.com/aurora-silicon/omarchy-aurora/actions/runs/50611240668) had reached text setup with one failed unit each. On both older boots systemd terminated aurora-lib-guard.service with SIGTERM.

| Omarchy hardware run | Kernel | First boot | Second boot | Guard on both boots |
| --- | --- | --- | --- | --- |
| 50611240668 | 7.3.0-1-80-ARCH | 14.65 s | 9.38 s | Terminated |
| 50652176328 | 7.3.0-1-83-ARCH | 10.17 s | 9.27 s | Completed before cleanup |

Both new runs had 16 KiB pages, zero failed units and no watchdog event. The kernel and initramfs in the published EFI image matched the inputs to both trials at SHA-256 prefixes `e29527210e68` and `f584ab7dc025`. The [corrected guard](https://github.com/aurora-silicon/alarm-aurora/pull/869) matched aurora-boot 41 at `2f56a59d0d0d`. The appended QA overlay contained no replacement guard. Both boot logs identified the saved Aura `dev-8785b07e4bf4` and U-Boot `2026.07-g5c0d5fe1a222`.

## What the setup test covered

The root, boot and EFI identifiers were stable. The root and boot identifiers agreed with the host readings. Both captures stopped at the interactive text wizard with the installation ID rebuild queued behind graphical.target. The runs establish guard completion and startup to setup. They leave the later rebuild, desktop login and Hyprland session untested.

## Saved installation

The [QA harness](https://github.com/aurora-silicon/aurora-platform/pull/131) returned to Fedora 45 twice with fresh boot IDs, trial markers spent, saved Stage 2 intact, SELinux Enforcing and zero failed units. Together with [Arch KDE](20261221-arch-kde-return.md) and [NixOS GNOME](20261221-nixos-gnome-return.md), that makes six clean returns.

An independent read after cleanup confirmed Linux `07adaadd88ab` (`7.3.0+`), the original `aurora-ref-7.3.0+` default, boot success 1 and no pending entry or trial marker. Kernel, Stage 2 and GRUB custom configuration hashes still began with `8797f7419806`, `0096324e9263` and `fb8d8d7874cf`.
