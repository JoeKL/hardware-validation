# Fedora 45 upgrade preview on the J316s M1 Pro

On 21 December 2026, DNF offered the updated graphics stack but held back all ten installed PipeWire packages, four fingerprint packages and two UPower packages. A read-only preview with a corrected set of version locks offered all 30 requested upgrades. **No packages were installed.** The saved installation remained on [Linux 07adaadd88ab](https://github.com/aurora-silicon/linux/commit/07adaadd88abfb8a267ce1dbe38487df10395319), 7.3.0+, firmware 27.2 and Aura dev-8785b07e4bf4.

## What changed in the preview

The installed file has 21 package locks. DNF stored a comment field on each entry. The fleet preview omitted those fields during serialization, so its TOML equality check correctly refused to proceed. After preserving the fields, the older preview still targeted PipeWire 1.6.11-1.fc45.aurora6 and expected UPower 1.91.5-7. [Fedora 45 Testing 20261220.2](https://github.com/aurora-silicon/fedora-aurora/releases/tag/testing-f45-20261220.2) serves PipeWire 1.6.12-1.fc45.aurora2 and UPower 1.91.5-8 instead.

| DNF view | Selected upgrades out of 30 | Still held |
| --- | ---: | --- |
| Installed version locks | 14 | PipeWire, fingerprint packages and UPower |
| Preserved comments, previous fleet targets | 20 | PipeWire |
| Preserved comments and current targets | 30 | None of these 30 |

The last two previews used the same cached metadata with a temporary read-only view of the proposed locks. Both kept five unrelated locks and released the four fingerprint and two UPower locks in that view. The final view selected the published versions for the ten PipeWire locks. The full-system preview selected the same 30 upgrades and replacements. Each focused preview also proposed aurora-stub-tools as a dependency.

The first attempt with an empty user cache stopped at repository signature verification. I used the system's normal trust configuration and refreshed metadata with DNF in assume-no mode. All previews stopped before installation. I checked the signed repository metadata and all 16 replacement RPM signatures independently. The installed package inventory, real version locks, kernel boot configuration, Stage 2 and initramfs hashes stayed unchanged. SELinux was enforcing and no system units failed.

## Open hardware tests

- [Touch ID](20261221-touchid-restore-controls.md#deep-sleep-and-touch-id-on-066102479ff6) restored enrolled identities across deep sleep. The saved installation had aurora-sep 1-40, libfprint 1.94.100 aurora11 and fprintd 1.94.5 aurora3. The corrected preview selected 1-41, aurora15 and aurora5 respectively. The normal upgrade, unlock and sudo with a real finger remain open in [#291](https://github.com/aurora-silicon/hardware-validation/issues/291).
- [SpeakerGuard](20261221-speaker-startup.md#pipewire-memory-policy-on-the-saved-boot) 0.88 was offered with the installed locks even though PipeWire remained on 1.6.11-1.fc45.aurora5. Verify the running filter after the upgrade and repeat the protected startup test under [#415](https://github.com/aurora-silicon/speakerguardd/issues/415). No audio stream was opened.
- All six installed Mesa packages could move from 26.3.0-46 to 27.0.0-12 with the current locks. The [saved desktop control](20261221-fedora-saved-return.md#after-the-restart) and [private graphics test after deep sleep](20261221-295-deep.md) passed. The updated desktop on aurora-agx still needs a live GLX and EGL check under [#295](https://github.com/aurora-silicon/hardware-validation/issues/295).

## The kernel offered with the desktop

The full-system preview also selected kernel-aurora, kernel-aurora-core and kernel-aurora-modules-extra 7.3.0-78.fc45.aurora.aarch64. These are the same payloads that reproduced [the GPU stall on J316s](20261221-beta78-gpu-sep.md) with Linux 9e644d8c8d06 and Aura 1.0.0b23.

I checked the signed repository index, primary metadata checksum, three release checksums and all three RPM signatures. For each package I compared the RPM header digest, payload digest and the SHA-256 of the complete unpacked cpio stream with the [original build](https://github.com/aurora-silicon/fedora-aurora/actions/runs/50632537828). All matched. The kernel image SHA-256 starts with `dd4dbb81c847`, as in the booted trial, and the drm_aurora module starts with `1b36757d71b4`.

| RPM | SHA-256 of the unpacked cpio stream in both builds |
| --- | --- |
| kernel-aurora | `435691f0202ae0f93471660f0000c3b7f9a18bb5ccfa89cbef59374e8a21892e` |
| kernel-aurora-core | `12c371a3eee57b6bfe9ca62234a4f5880351ee163ca30a29f93c54c00328b07b` |
| kernel-aurora-modules-extra | `9f4f6060400c01a94e61c874ab8768feefee86718f40eb09af33b26145bd348c` |

The [fix for Linux #7122](https://github.com/aurora-silicon/linux/pull/7126) merged after that build. The passing [deep sleep and graphics test](20261221-295-deep.md) used a later kernel and private Mesa. The installed desktop test remains open for a package containing the fix.

## Stored DNF transactions on the saved installation

I used DNF5 on J316s to generate two temporary stored transactions against the installed RPM database. For each one I supplied the signed packages locally and mounted the proposed locks read-only. The solver ran with an isolated network, repositories disabled and a read-only system except for its temporary working area. The initial service could not start with an extra privilege restriction because SELinux denied the transition to the RPM domain. I used the usual Fedora service transition with SELinux enforcing and pointed DNF’s scratch directory at the working area.

| Signed input | Actions in the DNF 1.0 transaction | Transaction JSON SHA-256 |
| --- | --- | --- |
| 16 held packages | 16 upgrades, 16 replacements | `84a15cd8c40de7d676ba7ea84d0ffc5a96bd7537e0c6217f5524f54dad941936` |
| 30 requested packages and aurora-stub-tools | 30 upgrades, 30 replacements, one install | `22894a2f2e49a6655347289db641af257ef8758cf370b655eeb23ea906a3386c` |

All 31 RPM signatures and headers matched the signed release metadata. Both plans passed the corrected pre-install check for the 16 previously held packages and the retention check for all eight protected audio and SEP packages. Each action, package identity and file path matched the expected list. Both plans were removed without replay. The installed RPM headers, locks, boot files and default entry stayed unchanged. Neither plan included a kernel. The full-system offer above still includes -78.

## Day-one candidate checks

As of 11:45 AEDT, the signed Fedora 45 Testing repository still served kernel -78 and Mesa -12. I verified the following **CI artifacts offline** to identify the binaries for the next tests. The running J316s installation did not change.

| Input | Evidence and scope |
| --- | --- |
| Kernel 7.3.0-79.fc45.aurora.aarch64 | [Fedora #1011 comparison](https://github.com/aurora-silicon/fedora-aurora/pull/1011#issuecomment-7897816975) at Linux 5d87fa79150a. The J316s trial files match the extracted RPMs, including all 2,011 modules. The expected live kernel notes digest begins `60bc9a82c4d6`. The reconstructed menu preserves the saved default and command line. |
| Controlled GPU workload | The one-shot kit pairs -79 with Aura 1.0.0b23 and the same Mesa -12 ff856dd1 used in the -78 failure. The two sets of 37 files differ only in the kernel release check. This keeps the kernel comparison separate from the installed desktop test. |
| Mesa 27.0.0-13.fc45.aurora | [Fedora #1001 build](https://github.com/aurora-silicon/fedora-aurora/actions/runs/50693289197/artifacts/17393322291) from fe9dfa4d. The DRI and Vulkan RPMs match the build manifest. The two arm64 libraries contain `(git-6ef90e9804)`, matching [the new pin](https://github.com/aurora-silicon/fedora-aurora/pull/1001). Their SHA-256 prefixes are `3b5386c6fd48` for libgallium and `db2fb047ce1c` for libvulkan_aurora. |

For [#295](https://github.com/aurora-silicon/hardware-validation/issues/295), compare the actual installed package versions, GLX renderer and EGL readbacks on aurora-agx against the deployed revision. A kernel trial with a private Mesa overlay cannot establish the installed desktop result.
