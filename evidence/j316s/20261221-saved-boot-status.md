# J316s saved boot security and attestation on firmware 27.2

**A fresh quote is unavailable on the saved installation.** Read-only checks at 02:35 and 02:36 AEDT on 21 December 2026 followed the [Fedora -78 trial](20261221-beta78-gpu-sep.md). The M1 Pro had returned to Fedora 45, Linux 7.3.0+ [07adaadd88ab](https://github.com/aurora-silicon/linux/commit/07adaadd88abfb8a267ce1dbe38487df10395319), Aura dev-8785b07e4bf4 and U-Boot 2026.07-g5c0d5fe1a222. System and OS firmware were both 27.2.

| Check | Saved system |
| --- | --- |
| Boot measurement directories under chosen/aurora,boot-security | 3 |
| EFI SecureBoot and SetupMode value bytes | 0 and 1 |
| Kernel lockdown and module signature enforcement | none and N |
| SEP devices | /dev/sep-key present, /dev/sep-attest absent |
| TPM | No character device, sysfs class device or TPM property under chosen |
| TCG log | No binary_bios_measurements under securityfs TPM directories |
| Touch ID service | aurora-sep-ready active, result success, exit 0 |
| System health | Same boot throughout, SELinux enforcing, zero failed units, saved entry selected, success 1 and next entry empty |

The checks read status files and counted devices and measurement directories. No key was read and no policy or enrollment changed. No quote was submitted for verification. The Touch ID service recovered on the saved boot. Finger matching remains untested.

The [December 18 b23 trial](20261218-b1-sweep-b06c27f1.md) had five measurements and an attestation device. [Earlier M1 trial evidence](20261217-boot-attestation.md) covers the measured log and strict verifier limitation. Those trial results remain separate from the installed system. [Platform #57](https://github.com/aurora-silicon/aurora-platform/issues/57) tracks enforcement and the remaining chain requirements.
