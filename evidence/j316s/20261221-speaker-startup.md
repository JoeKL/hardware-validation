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

## PipeWire memory policy on the saved boot

At 10:42 AEDT the saved Fedora 45 system still ran speakerguardd v2 0.75 (b9a33b4ca07f), aurora-audio 4.1-26, PipeWire 1.6.11-1.fc45.aurora5 and glibc 2.44-2. The supervisor was active. Exactly one PipeWire process mapped the installed SGv2 LV2 filter at its current inode. I read its status and counted memory mapping flags without opening an audio stream.

| Setting or measurement | Value |
| --- | --- |
| Transparent huge page policy | madvise |
| Base page and PMD huge page | 16 KiB and 32 MiB |
| khugepaged scan interval and max_ptes_none | 10,000 ms and 2,047 |
| Filter host THP_enabled | 1 |
| Mappings with the huge page hint | 5 |
| Eligible mappings and anonymous huge pages at sampling | 0 and 0 KiB |

The host still allowed transparent huge pages. This snapshot shows no active collapse and cannot establish the cause of the earlier interruption.

I separately verified the repository signature, package checksum and RPM signature for [Fedora 45 Testing 20261220.2](https://github.com/aurora-silicon/fedora-aurora/releases/tag/testing-f45-20261220.2). Its 0.88 AArch64 filter includes [#418](https://github.com/aurora-silicon/speakerguardd/pull/418). The [plugin requests the change at startup](https://github.com/aurora-silicon/speakerguardd/blob/6fd616d16ca2/crates/sgv2-lv2/src/lib.rs#L338) and the signed library contains two calls to prctl with PR_SET_THP_DISABLE and argument 1. The package was inspected offline.

After the upgrade, check that the running process maps the new filter and reports THP_enabled 0. The protected startup test still needs to run under load.
