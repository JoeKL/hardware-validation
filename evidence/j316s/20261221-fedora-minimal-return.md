# J316s Fedora Minimal and saved returns

On 21 December 2026, [Fedora Minimal 50642178723](https://github.com/aurora-silicon/fedora-aurora/actions/runs/50642178723) reached text setup twice on the headless M1 Pro with firmware 27.2. Both one-shots booted the image kernel and root using a copy of the saved Stage 2. The default stayed on the installed Fedora 45 system.

| Observation | First boot | Second boot |
| --- | --- | --- |
| Text setup ready | 12.80 s | 10.56 s |
| SELinux, failed units | Enforcing, 0 | Enforcing, 0 |
| SEP ready with 12 endpoints | 5,492 ms | 3,536 ms |
| Touch ID report | Capture ended during loader startup | Ready with no fingerprint enrolled |
| Trial marker on saved return | Spent | Spent |
| Saved Stage 2 | Unchanged | Unchanged |

Both kernel images matched SHA-256 prefix `dd4dbb81c847`, Linux [9e644d8c8d06](https://github.com/aurora-silicon/linux/commit/9e644d8c8d067413fb42a91ca4613e436794a53e) packaged as `7.3.0-78.fc45.aurora.aarch64`. Both kernel journals identify Aura `dev-8785b07e4bf4` and U-Boot `2026.07-g5c0d5fe1a222`. The image contained the b23 RPM. The one-shots did not boot that Stage 2.

## Touch ID remains partial

The [earlier b23 trial](20261221-beta78-gpu-sep.md#touch-id) used installed aurora-sep 1-37 and update-aura 20261124-6. The sensor attached but fingerprint restore failed. The Minimal image had aurora-sep 1-40, update-aura 20261124-27 and aurora-touchid-rearm 1-8. Its ESP was a loop device. On the second boot the mirror helper reported the system ESP unmounted and the readiness service explicitly reported an empty enrollment. Neither trial verifies enrolled fingerprints through the packaged b23 upgrade. [Issue 291](https://github.com/aurora-silicon/hardware-validation/issues/291) remains open.

## Reboot and saved installation

The two returns had fresh boot IDs, no failed units, SELinux Enforcing and no pending entry. After cleanup, an independent check on the saved system confirmed Linux `07adaadd88ab` (7.3.0+), Aura `dev-8785b07e4bf4`, boot success 1 and no trial marker. The SHA-256 prefixes for the kernel (`8797f7419806`), Stage 2 (`0096324e9263`) and custom.cfg (`fb8d8d7874cf`) matched the [original setup](20261221-fedora-saved-return.md). The saved readiness service reported the enrolled fingerprints restored and matching usable. No finger was tested.
