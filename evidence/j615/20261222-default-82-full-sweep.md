# J615 (MacBook Air 15" M3, T8122) — Default Fedora 45 Testing (`7.3.0-82`, `9a11280f695c`) Verification Sweep

- **Date:** 2026-12-22
- **Machine:** Apple MacBook Air 15" M3 (`apple,j615`, `apple,t8122`, `G15G C0`)
- **Kernel:** `7.3.0-82.fc45.aurora.aarch64` (`linux` commit `9a11280f695c`, `/sys/kernel/notes` SHA-256 prefix `c92d2ea9ab68b7d7`)
- **Firmware / Boot chain:** OS FW `27.2`, System FW `27.2`, Stage 1 `1.0.0b20-179-gb8c198bd`, Stage 2 `dev-8785b07e4bf4`, U-Boot `2026.07-g5c0d5fe1a222`
- **Packages:** `kernel-aurora-7.3.0-82.fc45.aurora.aarch64`, `mesa-aurora-{dri,vulkan}-drivers-27.0.0-15.fc45.aurora.aarch64` (`Mesa 27.0.0-devel git-5670561c7f`), `gstreamer1-plugins-good-1.28.10-2.fc45.aurora2.aarch64` (includes AVE `v4l2h264enc`/`v4l2h265enc` Patch907), `gnome-shell-51.2-1.fc45.aurora2.aarch64`, `speakerguardd-v2-1.0.0~alpha.2-0.90.20261221git8fda6b077471.fc45.aarch64`, `aurora-audio-4.1-35.fc45.noarch`, `aurora-gnome-topbar-44-91.fc45.noarch`
- **Cmdline:** default Fedora 45 (`ro rootflags=subvol=root rhgb quiet loglevel=3 rd.udev.log_level=3 systemd.show_status=auto panic=10 systemd.watchdog_sec=60`)
- **Boot health:** `SELinux=Enforcing`, `0` failed systemd units, `saved_entry=69a6cf506c21409daae09715a0f96ba4-7.3.0-82.fc45.aurora.aarch64`, `next_entry` empty, `0` kernel oops/BUG/WARNING/ChannelError/DART faults.

## Summary of Verified Subsystems

1. **Boot, Reboot & Stub 27.2 (`boot`, `reboot`, `stub-272`, `boot-kbd-internal`):**
   - Clean reboot from `7.3.0-79` into `7.3.0-82.fc45.aurora.aarch64` in 25s (`boot_id=fad1b3a9-c872-44db-9cd2-417da8ded5c7`), `OS_FW=27.2`, `SYS_FW=27.2`, `SELinux=Enforcing`, `FAILED_UNITS=0`.
   - Internal Apple MTP keyboard/trackpad active at boot and in Linux.

2. **Display, Notch & Capture Privacy Overlay (`display`, `notch`, `capture-privacy-overlay`):**
   - `card1-eDP-1`: `status=connected enabled=enabled dpms=On modes=6 first=2880x1864`.
   - `apple-panel-bl`: `actual=500 max=500 power=0`; `aurora,show-notch=1` present in DT.
   - `apple-dcp 28ec00000.dcp`: V27 panel initialized cleanly; remains `connected/enabled/dpms=On` after `s2idle` + `deep x2`.

3. **GPU, Borealis Vulkan, Gallium GLES & RT/Mesh (`gpu`, `gpu-rt-mesh`):**
   - `vulkaninfo`: `apiVersion=1.4.370`, `deviceName=Apple M3 (G15G C0)`, `driverName=Borealis`, `driverInfo=Mesa 27.0.0-devel (git-5670561c7f), Borealis`.
   - Extensions present: `VK_EXT_mesh_shader`, `VK_KHR_acceleration_structure`, `VK_KHR_cooperative_matrix`, `VK_KHR_ray_query`, `VK_KHR_ray_tracing_pipeline`.
   - Borealis probes: `vk_probe_3505` `96/96 PASS`, `vk_probe_3506` `4096/4096 PASS`, `vk_probe_3493` `48/1152 PASS`, `vk_probe_3366` `16/16 PASS`.
   - Gallium probes (`OpenGL ES 3.2 Mesa 27.0.0-devel git-5670561c7f`): `gl_probe_3496` `128/128 PASS`, `gl_probe_3497` `64/64 PASS`, `gl_probe_3498` `458/458 PASS` (`fds 8->8`), `gl_query_3501` `256/256 PASS`.

4. **CPU, cpufreq, cpuidle, PMU & Crypto AES (`cpu-info`, `cpufreq`, `cpuidle`, `perf-pmu`, `crypto-aes`):**
   - 8 CPUs (`aarch64`, CPU parts `0x042`/`0x043`), `apple-cpufreq` (`policy0 696000..4056000`, `policy1 744000..2748000`).
   - `cpuidle`: `apple_idle`, `S0=15126->16710`, `S1=10167->14338` across sweep + sleep.
   - PMU: `apple_t8122_pmu` present and `perf stat -e cycles` succeeds.
   - Crypto: 27 AES drivers in `/proc/crypto`; `AF_ALG` `cbc(aes)` + `xts(aes)` encrypt/decrypt roundtrip `PASS`.

5. **SMC, Power, MagSafe, USB-PD, Power Profiles, Kbd Backlight & NVRAM (`smc`, `battery`, `magsafe`, `usb-pd`, `power-profiles`, `kbd-backlight`, `nvram`):**
   - `RTC_DEV=rtc1` (`apple-pmu-rtc`), `15` hwmon devices.
   - `macsmc-ac` (`Mains`, `online=1`), `macsmc-battery` (`Full`, `cap=100`), `tps6598x-source-psy-1-{08,0a,0c}` (`3` Type-C ports, `2` partners).
   - `powerprofilesctl`: `balanced -> power-saver -> balanced`.
   - Keyboard backlight: `max=255`, `34 -> 32 -> 34`.
   - `aurora-nvram read`: `37` NVRAM variables read cleanly.

6. **Wi-Fi, 6 GHz, WoWLAN, Bluetooth, NFC, Sensors, USB, TB-P2P, Input & NVMe (`wifi`, `wifi-6ghz`, `wake-on-lan`, `bluetooth`, `nfc`, `sensors-aop`, `usb`, `tb-p2p`, `input`, `nvme`):**
   - `wld0` `UP`/`LOWER_UP` before and after `s2idle` + `deep x2`; `WIFI_6GHZ_CHANNELS=50`; `WoWLAN` enabled (`wake up on magic packet`).
   - Bluetooth `Powered: yes` before and after `deep x2`.
   - NFC `apple-stockholm 4-09`: `NCI 1.0 controller, manufacturer 0x04, firmware 41010160, 0 RF interfaces; parked off`.
   - `IIO_DEVS=6` (`aop-sensors-*`).
   - USB/Thunderbolt: `dwc3-apple` + Thunderbolt domains + `thunderbolt0` present; NVMe root disk healthy.

7. **SEP, Touch ID, ANE, Security (`sep`, `touchid-internal`, `ane`, `device-security`, `secure-boot`, `boot-attestation`):**
   - `/dev/sep-{attest,bio,bio-rearm,key,pnon}` present; `fprintd-list user` reports enrolled `Apple secure enclave fingerprint sensor (press)` (`2` prints).
   - `/dev/accel/accel0` bound to `ane_t6021` (`apple,t8122-ane`, `/soc/ane@310000000`).
   - `fwupdmgr security --force`: Secure Enclave driver Found, Stage 1 manifest hash Found, fwupd plugins Untainted, Linux kernel Untainted; `BOOT_MEAS=5`, `LOCKDOWN=[none] integrity confidentiality` (Stage 2 signature / UEFI Secure Boot remain disabled -> `secure-boot` & `boot-attestation` stay `partial`).

8. **Audio & Microphones (`mics`, `speakers` silent check only):**
   - Quiet-hours compliant: no built-in speaker playback performed. `speakerguardd-v2.service` `active`, `0` errors in journal; PipeWire `sgv2.speaker.j615`/`sgv2.sense.j615` filter active (`speakers` stays `partial` pending authorized playback window).
   - Microphones: `AppleJ615Mic` (`hpai` + `lpai`) present; `arecord -D plughw:0,0 -f S16_LE -r 48000 -c 2 -d 1` captured `192044` bytes cleanly.

9. **Camera & Media Accelerators (`camera`, `video`, `av1`, `video-enc`, `jpeg`, `prores`, `scaler`):**
   - Camera (`FaceTime HD Camera`, `platform:2a4000000.isp`, `/dev/video0`): 10-frame MMAP capture **post-deep-sleep** succeeded (`31104000` bytes).
   - **AVE hardware video encode (`video-enc`, `/dev/video18`, `/dev/video19`):**
     - `ffmpeg` `h264_v4l2m2m` 720p30: `68531` bytes PASS; `hevc_v4l2m2m` 720p30: `32400` bytes PASS.
     - **GStreamer (`gstreamer1-plugins-good-1.28.10-2.fc45.aurora2` Patch907):** `v4l2h264enc` 1080p30 (`515996` bytes PASS) and `v4l2h265enc` 1080p30 (`620125` bytes PASS)!
   - **AVD hardware video decode (`video`, `av1`, `/dev/video14`):** `v4l2slh264dec` PASS, `v4l2slh265dec` PASS, `v4l2slav1dec` PASS.
   - **Apple Scaler/CSC (`scaler`, `/dev/video17`):** `v4l2convert` 640x360 -> 384x216 NV12 (`1866240` bytes PASS).
   - **Apple JPEG (`jpeg`, `/dev/video10..13`):** `v4l2jpegenc` + `v4l2jpegdec` NV12 PASS.
   - **Apple ProRes (`prores`, `/dev/video15..16`):** `apple-prores` encoder (`NV16 -> PRES`) and decoder (`PRES -> P216`) devices present and active.

10. **Suspend & Deep Sleep (`s2idle`, `deep-sleep`):**
    - `SUSPEND_BEFORE=0/0` -> `rtcwake -d rtc1 -m freeze -s 10` (`1/0`) -> `rtcwake -d rtc1 -m mem -s 15` (`2/0`) -> `rtcwake -d rtc1 -m mem -s 15` (`3/0`).
    - Post-deep: `eDP-1` `connected/enabled/dpms=On`, `apple-panel-bl` `500/500`, `wld0` `UP/LOWER_UP`, Bluetooth `Powered: yes`, `/dev/video0` 10-frame MMAP capture `31104000` bytes, `0` kernel faults.
