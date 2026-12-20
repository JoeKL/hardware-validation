# J316s speaker provisioning during first boot

The [saved Fedora 45 session](20261221-fedora-default-route.md) selected the protected output on the headless 16-inch M1 Pro. The ten first-boot samples below ended while automatic speaker setup was still pending. They leave speaker activation after a fresh installation unverified.

The saved system used firmware 27.2, Linux `07adaadd88ab`, Aura `dev-8785b07e4bf4` and U-Boot `5c0d5fe1a222`. WirePlumber selected `sgv2.voicing.j316` at priority 1000. RawSpeakers remained internal at priority 0. The installed speakerguardd v2 version was 0.75.

## First-boot samples

Each disposable installation booted twice on the same Mac using the saved Stage 2. The table uses the systemd unit list captured on each boot. A queued start means `aurora-speaker-upgrade.service` was inactive with a start job pending. An activating start means the job had begun.

| Profile and build | Guest kernel | First boot | Second boot |
| --- | --- | --- | --- |
| [Arch KDE 50648933077](20261221-arch-kde-return.md) | 7.3.0-1-83-ARCH | Queued | Activating |
| [Fedora KDE 50645910319](20261221-fedora-kde-return.md) | 7.3.0-78.fc45.aurora.aarch64 | Activating | Activating |
| [Fedora Minimal 50642178723](20261221-fedora-minimal-return.md) | 7.3.0-78.fc45.aurora.aarch64 | Queued | Queued |
| [NixOS GNOME 50648578450](20261221-nixos-gnome-return.md) | 7.3.0-9e644d8c8d06 | Activating | Activating |
| [Omarchy Hyprland 50652176328](20261221-omarchy-return.md) | 7.3.0-1-83-ARCH | Queued | Queued |

All ten unit lists showed `speakerguardd-v2.service` inactive and dead. Each journal recorded a pending interface switch. Eight QA reports returned `success` for the supervisor's systemd result alongside that inactive state. The two NixOS reports omitted the field. A successful result alone cannot establish that the supervisor ran.

These observations come from the archived [first-boot tests](https://github.com/aurora-silicon/aurora-platform/pull/131) on 21 December 2026. They show neither a completed upgrade nor a failed one. A fresh user session after automatic provisioning and the [startup test under load](https://github.com/aurora-silicon/speakerguardd/issues/415) remain open. No playback was attempted.
