# J615 (MacBook Air 15-inch M3, T8122) — Promoted Fedora 45 `7.3.0-79` Display & Deep Sleep Verification

- **Date:** 2026-12-22 (AEDT)
- **Board:** `j615` (MacBook Air 15-inch M3, `apple,j615`, T8122 / G15G C0, stub firmware `27.2`)
- **Saved default kernel:** `7.3.0-79.fc45.aurora.aarch64` (Linux main `5d87fa79150a`, `/sys/kernel/notes` SHA-256 `b054c10149e057a0`, includes `#6724` / `#6636` panel DPMS/restart fix)
- **Stage 2 / Packages:** committed `/boot/efi/aura/stage2.bin` `dev-8785b07e4bf4` (`35147ed8e0be`; `aura-1.0.0~b23-2.fc45` and `uboot-aurora-2026.07-33.fc45` installed, Stage 2 update deferred pending explicit `aura/stage2.bin` promotion), `Mesa 27.0.0-devel (git-6ef90e9804)` (Borealis), `speakerguardd-v2-1.0.0~alpha.2-0.90.20261221git8fda6b077471.fc45`, `aurora-audio-4.1-34.fc45`, `pipewire-1.6.12-1.fc45.aurora2`.
- **Boot:** clean saved default boot (`boot_id=ffba6f01-2b80-4a76-be1a-178354aa8667`, `trial=none`, default cmdline, `SELinux=Enforcing`, `0` failed units, `boot_success=1`, `next_entry` empty).

## Display (`eDP-1`) Across Boot, `s2idle`, and `deep x2`

| Phase | `boot_id` | `eDP-1` status / enabled / DPMS | Mode | Backlight (`actual`/`max`, `bl_power`) | `suspend_stats` (`success`/`fail`) | DCP / kernel faults |
|---|---|---|---|---|---|---|
| `boot` | `ffba6f01` | `connected` / `enabled` / `On` | `2880x1864` (6 modes) | `26/500`, `bl_power=0` | `0/0` | `0` (`DCP_LINES=40`) |
| `s2idle x1` (`rtc1 freeze 10s`) | `ffba6f01` | — | — | — | `1/0` | `0` |
| `deep x1` (`rtc1 mem 15s`) | `ffba6f01` | `connected` / `enabled` / `On` | `2880x1864` (6 modes) | `26/500`, `bl_power=0` | `2/0` | `0` (`DCP_LINES=124`) |
| `deep x2` (`rtc1 mem 15s`) | `ffba6f01` | `connected` / `enabled` / `On` | `2880x1864` (6 modes) | `26/500`, `bl_power=0` | `3/0` | `0` (`DCP_LINES=207`) |

- External connectors (`DP-1`, `DP-2`): `disconnected` (no external display attached).
- Combined with the matched-DT `1.0.0b23` + `b06c27f1` (`#6724`) one-shot verification (`fedora-aurora#905`), internal `eDP-1` panel bring-up and lit deep-sleep recovery are confirmed on both matched DT and the promoted signed Testing default `7.3.0-79`.

## Post-Wake Subsystem Checks (`ffba6f01`, after `s2idle x1` + `deep x2`)

- **GPU:** `vulkaninfo --summary` reports `Apple M3 (G15G C0)`, `driverName = Borealis`, `apiVersion = 1.4.370`, `Mesa 27.0.0-devel (git-6ef90e9804)`.
- **Network / BT:** `wld0 UP` (`LOWER_UP`), Bluetooth `Powered: yes`.
- **SEP / Touch ID:** `/dev/sep-{attest,bio,bio-rearm,key,pnon}` present; `fprintd-list` reports 1 device with 2 enrolled fingerprints.
- **ANE / NVMe:** `/dev/accel/accel0` present; `nvme0n1`/`nvme0n2`/`nvme0n3` online.
- **Speakers (silent check only — quiet hours):** `speakerguardd-v2.service` `active (running)`, `0` journal error lines, `0` gate refusals, `0` qualification failures, `Volume: 0.00 [MUTED]` (audible measurement deferred to an authorized daytime window).
- **Desktop-smooth note:** installed `/boot/dtb-7.3.0-79.fc45.aurora.aarch64/apple/t8122-j615.dtb` carries `apple,iomfb-surfaces = [1, 1, 0, 0]` (`#6801`), while the live committed Stage 2 (`dev-8785b07e4bf4`) does not yet carry it (`desktop-smooth` remains `partial` until J615's Stage 2 `aura/stage2.bin` is promoted to `1.0.0b23` + `-79` DTBs).
