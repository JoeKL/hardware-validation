# J316s Fedora KDE startup and saved Fedora returns

The M1 Pro on firmware 27.2 reached Plasma Login twice with [Fedora KDE 50645910319](https://github.com/aurora-silicon/fedora-aurora/actions/runs/50645910319). Both boots used 16 KiB pages, SELinux Enforcing and Linux `7.3.0-78.fc45.aurora.aarch64`.

| Guest boot | Ready | Failed units | Watchdog | SEP ready | Return to saved Fedora |
| --- | ---: | ---: | --- | ---: | --- |
| First | 19.69 s | 0 | No | 5,485 ms | Clean |
| Second | 14.98 s | 0 | No | 3,536 ms | Clean |

## Inputs and scope

All five [release parts](https://github.com/aurora-silicon/fedora-aurora/releases/tag/payload-fedora-kde-50645910319) matched the published checksums. The 5,048,653,769 combined bytes matched the [J316s catalog](https://github.com/aurora-silicon/aurora-distributions/blob/628268af/site/installer/Profiles/fedora-kde/catalog.json) at SHA-256 `c4a06e5dbd96c327466122466f69e6a8559a147ffc497fbafce209d99ce2a481`. Kernel and base initramfs on both boots matched the shipped boot image at `dd4dbb81c847` and `345e0ae456d4` before the QA overlay. The guest journals identify saved Aura `dev-8785b07e4bf4` and U-Boot `2026.07-g5c0d5fe1a222`. The packaged J316s Stage 2 at `e4dfb06398c3` was not exercised.

Root grew on the first boot. Root, boot and EFI identifiers were stable and matched the installation values. Both captures showed the installation ID writer running with its marker present. The [collector used for this run](https://github.com/aurora-silicon/aurora-platform/tree/e20420f/qa/firstboot) predates [the change to wait for the writer](https://github.com/aurora-silicon/aurora-platform/pull/138). These results leave a completed initramfs rebuild unverified.

Plymouth responded on both boots. This headless machine had no enabled display, so there is no animation or interactive login verdict. Both guests reported an empty fingerprint enrollment on the disposable installation. [Touch ID on the updated stack](https://github.com/aurora-silicon/hardware-validation/issues/291) still needs separate verification.

## Saved installation

Both returns had fresh boot IDs, spent trial markers, the unchanged Stage 2 slot, zero failed units and SELinux Enforcing. This brings the count to eight clean saved returns across [Arch KDE](20261221-arch-kde-return.md), [NixOS GNOME](20261221-nixos-gnome-return.md), [Omarchy](20261221-omarchy-return.md) and Fedora KDE.

The independent post-cleanup check verified Linux `07adaadd88ab` (`7.3.0+`), default `aurora-ref-7.3.0+`, boot success 1, no pending entry, no trial marker and zero remaining trial directories. Kernel, Stage 2 and GRUB configuration SHA-256 prefixes were unchanged at `8797f7419806`, `0096324e9263` and `fb8d8d7874cf`. The saved SEP service reported enrollment restored and matching available. No finger was tested.
