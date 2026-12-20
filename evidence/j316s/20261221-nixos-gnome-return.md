# J316s NixOS GNOME startup and saved Fedora returns

On 21 December 2026, the headless 16-inch M1 Pro on system firmware 27.2 booted [NixOS GNOME 50648578450](https://github.com/aurora-silicon/nixos-aurora/actions/runs/50648578450) twice using the [first-boot QA harness](https://github.com/aurora-silicon/aurora-platform/pull/131). Each trial ran on a disposable disk image with an appended QA collector and a copy of the saved Stage 2. The default remained Fedora 45.

| Observation | First boot | Second boot |
| --- | --- | --- |
| Startup time | 24.94 s | 23.08 s |
| Graphical target and display manager | Active | Active |
| Failed units in raw report and system unit list | 0 | 0 |
| Root size | 24.49 GiB | 24.49 GiB |
| Watchdog triggered | No | No |
| Trial marker on return | Spent | Spent |
| Stage 2 on return | Unchanged | Unchanged |
| Saved SELinux and failed units | Enforcing, 0 | Enforcing, 0 |

The boot partition matched the CI image at SHA-256 prefix `3f5f1d6ebf87`. Both staged kernels matched the packaged kernel at `716d0fbb1342`, Linux [9e644d8c8d06](https://github.com/aurora-silicon/linux/commit/9e644d8c8d067413fb42a91ca4613e436794a53e) with 16 KiB pages. The root grew by 2 GiB on the first boot. The observed root and boot IDs matched the host readings on both boots. This profile used the image IDs. Both journals identified the installed Aura `dev-8785b07e4bf4` and U-Boot `2026.07-g5c0d5fe1a222`.

## Scope of the graphical check

Each journal recorded one GNOME Shell Wayland startup. Neither journal showed a crash matching [the reported GNOME issue](https://github.com/aurora-silicon/nixos-aurora/issues/686) or activity from GNOME Software or xdg-desktop-portal. The test ended at the greeter. User login, application startup, the proxy lookup and interactive display quality remain unverified.

## Saved installation

As after [Arch KDE](20261221-arch-kde-return.md), both saved returns had fresh boot IDs. A separate read after cleanup confirmed Linux `07adaadd88ab` (`7.3.0+`), saved entry `aurora-ref-7.3.0+`, boot success 1, no pending entry, no trial marker and no leftover trial directory. Kernel, Stage 2 and GRUB custom configuration SHA-256 prefixes remained `8797f7419806`, `0096324e9263` and `fb8d8d7874cf`. The saved readiness service reported restored enrollment.
