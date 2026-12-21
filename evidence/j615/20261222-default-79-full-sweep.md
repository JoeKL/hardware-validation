# J615 (MacBook Air 15-inch M3, T8122) — Promoted Fedora 45 `7.3.0-79` Full Column Verification

- **Date:** 2026-12-22 (AEDT)
- **Board:** `j615` (MacBook Air 15-inch M3, `apple,j615`, T8122 / G15G C0, stub firmware `27.2`)
- **Saved default kernel:** `7.3.0-79.fc45.aurora.aarch64` (Linux main `5d87fa79150a`, `/sys/kernel/notes` SHA-256 `b054c10149e057a0`)
- **Stage 2 / Boot chain:** Stage 1 `1.0.0b20-179-gb8c198bd`, committed `/boot/efi/aura/stage2.bin` `dev-8785b07e4bf4` (`35147ed8e0be`), U-Boot `2026.07-g5c0d5fe1a222`
- **Userspace:** `Mesa 27.0.0-devel (git-6ef90e9804)` (Borealis), `gstreamer1-1.28.10-1.fc45`, `gstreamer1-plugins-good-1.28.10-2.fc45.aurora1`, `libva-v4l2-request-avd-1.3.r11-7.fc45.aurora`, `speakerguardd-v2-1.0.0~alpha.2-0.90.20261221git8fda6b077471.fc45`
- **Boot state:** `boot_id=ffba6f01-2b80-4a76-be1a-178354aa8667`, default cmdline, `SELinux=Enforcing`, `0` failed systemd units, `boot_success=1`, `next_entry` empty.

## Subsystem Results (`7.3.0-79.fc45.aurora.aarch64`, `ffba6f01`)

| Cell | Result | Evidence |
|---|---|---|
| `stub-272` | PASS | `os_fw=27.2`, `sys_fw=27.2`, `stage1=1.0.0b20-179-gb8c198bd`, `stage2=dev-8785b07e4bf4`, `uboot=2026.07-g5c0d5fe1a222` |
| `cpu-info` | PASS | `cpus=8`, `aarch64`, CPU parts `0x042` / `0x043` |
| `notch` | PASS | `show_notch=1`; `apple-dcp 28ec00000.dcp: Detected display with notch of 64 pixel (shown)` |
| `capture-privacy-overlay` | PASS | `edp=none`, `cam=none`, DT surface + indicator present |
| `gpu-rt-mesh` | PASS | 5/5 Vulkan extensions present on Borealis (`Mesa 27.0.0-devel (git-6ef90e9804)`): `VK_EXT_mesh_shader`, `VK_KHR_acceleration_structure`, `VK_KHR_cooperative_matrix`, `VK_KHR_ray_query`, `VK_KHR_ray_tracing_pipeline` |
| `device-security` | PASS | `fwupdmgr security` PASS: `attrs=17`, `sep=found`, `s1=found`, `tainted=not-tainted` |
| `input` | PASS | `Apple MTP keyboard` present, `0` DART faults |
| `boot-kbd-internal` | PASS | `uboot=2026.07-g5c0d5fe1a222`, `spi_kbd_ok=1`, `0` DART faults |
| `smc` | PASS | `rtc=rtc1` (`apple-pmu-rtc`), `hwmon=15` |
| `battery` | PASS | `cap=100%`, `status=Full` |
| `magsafe` | PASS | `macsmc-ac online=1`, `bat=100% Full` |
| `usb-pd` | PASS | `typec_ports=3`, `partners=2` |
| `power-profiles` | PASS | D-Bus round-trip `balanced -> power-saver -> balanced` (`low-power -> balanced`) |
| `cpufreq` | PASS | `policy0:apple-cpufreq:696000-4056000`, `policy1:apple-cpufreq:744000-2748000` |
| `cpuidle` | PASS | `driver=apple_idle`, `s0=364709->364710`, `s1=347616->347685` |
| `perf-pmu` | PASS | `dev=apple_t8122_pmu` PASS, `cycles=13338942` |
| `kbd-backlight` | PASS | `max=255`, round-trip `0 -> 32 -> 0` |
| `nvram` | PASS | `aurora-nvram vars=37` (read-only) |
| `crypto-aes` | PASS | 12 AES SIO/CE drivers active (`cbc/ctr/ecb-aes-apple-sio` + CE), `AF_ALG cbc+xts` round-trip OK |
| `nfc` | PASS | `apple-stockholm 4-09: NCI 1.0 controller, manufacturer 0x04, firmware 41010160, 0 RF interfaces; parked off` |
| `sensors-aop` | PASS | `iio_count=6`: `aop-sensors-als`, `aop-sensors-als-temp`, `aop-sensors-devmotion6`, `aop-sensors-las`, `aop-sensors-accel`, `aop-sensors-gyro` |
| `usb` | PASS | `dwc3_apple=2`, `typec_ports=3`, `tb_domains=2`, `usb_devs=4` |
| `tb-p2p` | PASS | `thunderbolt0: UP`, `domains=2` |
| `touchid-lid-disable` | PASS | `SW_LID 0 -> 1 -> 0`: `FPRINT=1 -> 0 -> 1` |
| `mic-lid-disconnect` | PASS | `SW_LID 0 -> 1 -> 0`: `MIC=2 -> 0 -> 2` |
| `wifi-6ghz` | PASS | `phy0 6ghz_channels=52` |
| `wake-on-lan` | PASS | `WoWLAN is enabled: * wake up on magic packet` |
| `camera` | PASS | `apple-isp` 10-frame MMAP pre-deep (`31,104,000` B) + `rtcwake -d rtc1 -m mem -s 15` (`suspend_stats=4/0`) + 10-frame MMAP post-deep (`31,104,000` B) |
| `jpeg` | PASS | Encode `/dev/video10` (PSNR `39.503621`), decode `/dev/video11` (PSNR `72.528374`) |
| `prores` | PASS | Decode `/dev/video17` (PSNR `64.627869`), 720p encode `3,377,445` B |
| `scaler` | PASS | `v4l2convert` `384x216x30 = 870,912` B (PSNR `39.095381`) |
| `av1` | PASS | AVD `v4l2slav1dec` bit-exact (`hw=955a265a7e26cb10`, `sw=955a265a7e26cb10`, PSNR `inf`) |
| `video` | PASS | AVD bit-exact decode: H.264 `v4l2slh264dec` (`74e44bf3e8e0f0e4`), HEVC `v4l2slh265dec` (`3fd6203f07d551be`), VP9 `v4l2slvp9dec` (`3dcfbee00db57560`) |

## Video Encoder Note (`video-enc` held pending investigation)

- `ffmpeg -c:v h264_v4l2m2m` (`17,630` B, `6.21x`) and `ffmpeg -c:v hevc_v4l2m2m` (`18,434` B, `6.11x`) on `/dev/video18` (`apple-ave`, 1-plane `NV12`) both PASS with `0` kernel errors.
- GStreamer `v4l2h264enc` and `v4l2h265enc` (`gstreamer1-plugins-good-1.28.10-2.fc45.aurora1`) crash with `SIGSEGV` (`SEGV_MAPERR`) when negotiating 2-plane `NM12` (`V4L2_PIX_FMT_NV12M`); `video-enc` cell update is deferred pending root-cause diagnosis.
