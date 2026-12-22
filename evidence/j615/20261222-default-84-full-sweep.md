# J615 (MacBook Air 15" M3, T8122) — Default Fedora 45 Testing (`7.3.0-84`, `94f58732cb79`) Verification Sweep

- **Date:** 2026-12-22
- **Machine:** Apple MacBook Air 15" M3 (`apple,j615`, `apple,t8122`, `G15G C0`)
- **Kernel:** `7.3.0-84.fc45.aurora.aarch64` (`linux` commit `94f58732cb79`, `/sys/kernel/notes` SHA-256 prefix `ce05ed44b68ece7a`)
- **Firmware / Boot chain:** OS FW `27.2`, System FW `27.2`, Stage 1 `1.0.0b20-179-gb8c198bd`, Stage 2 `dev-8785b07e4bf4`, U-Boot `2026.07-g5c0d5fe1a222`
- **Packages:** `kernel-aurora-7.3.0-84.fc45.aurora.aarch64`, `mesa-aurora-{dri,vulkan}-drivers-27.0.0-17.fc45.aurora.aarch64` (`Mesa 27.0.0-devel git-ede6b1ff5d`), `gstreamer1-plugins-good-1.28.10-2.fc45.aurora2.aarch64`, `gnome-shell-51.2-1.fc45.aurora2.aarch64`, `speakerguardd-v2-1.0.0~alpha.2-0.90.20261221git8fda6b077471.fc45.aarch64`, `aura-1.0.0~b23.1-1.fc45.aarch64`, `uboot-aurora-2026.07-33.fc45.aarch64`, `aurora-audio-4.1-36.fc45.noarch`, `aurora-gnome-topbar-44-92.fc45.noarch`
- **Cmdline:** default Fedora 45 (`ro rootflags=subvol=root rhgb quiet loglevel=3 rd.udev.log_level=3 systemd.show_status=auto panic=10 systemd.watchdog_sec=60`)
- **Boot health:** `SELinux=Enforcing`, `0` failed systemd units (pre and post sleep), `aurora-sep.service=active`, `saved_entry=69a6cf506c21409daae09715a0f96ba4-7.3.0-84.fc45.aurora.aarch64`, `next_entry` empty, `0` kernel oops/BUG/WARNING/ChannelError/DART faults.

## Summary of Verified Subsystems

1. **Boot, Reboot & Stub 27.2 (`boot`, `reboot`, `stub-272`, `boot-kbd-internal`):**
   - Clean `dnf upgrade --refresh` and reboot from `7.3.0-82` into `7.3.0-84.fc45.aurora.aarch64` in 25 s (`boot_id=ada8d2c7-85f0-4e40-811b-1808775d92c2`), `OS_FW=27.2`, `SYS_FW=27.2`, `SELinux=Enforcing`, `FAILED_UNITS=0`, `AURORA_SEP=active`.
   - Internal Apple MTP keyboard and Force Click multi-touch trackpad active at boot and in Linux.

2. **Display, Notch & Capture Privacy Overlay (`display`, `notch`, `capture-privacy-overlay`):**
   - `card1-eDP-1`: `status=connected enabled=enabled dpms=On modes=6 first=2880x1864`.
   - `apple-panel-bl`: `actual=496 max=500 power=0`; `aurora,show-notch=1` present in DT.
   - `apple-dcp 28ec00000.dcp`: V27 panel initialized cleanly; remains `connected/enabled/dpms=On` after `s2idle` + `deep x2`.

3. **GPU, Borealis Vulkan, Gallium GLES & RT/Mesh (`gpu`, `gpu-rt-mesh`):**
   - `vulkaninfo`: `apiVersion=1.4.370`, `deviceName=Apple M3 (G15G C0)`, `driverName=Borealis`, `driverInfo=Mesa 27.0.0-devel (git-ede6b1ff5d), Borealis`.
   - Extensions present: `VK_EXT_mesh_shader`, `VK_KHR_acceleration_structure`, `VK_KHR_cooperative_matrix`, `VK_KHR_ray_query`, `VK_KHR_ray_tracing_pipeline`.
   - Borealis probes (`MESA_SHADER_CACHE_DISABLE=1`): `vk_probe_3505` `96/96 PASS`, `vk_probe_3506` `4096/4096 PASS`, `vk_probe_3493` `48/1152 PASS`, `vk_probe_3366` `16/16 PASS`.
   - Gallium probes (`OpenGL ES 3.2 Mesa 27.0.0-devel git-ede6b1ff5d`): `gl_probe_3496` `128/128 PASS`, `gl_probe_3497` `64/64 PASS`, `gl_probe_3498` `458/458 PASS` (`fds 8->8`), `gl_query_3501` `256/256 PASS`.

4. **CPU, cpufreq, cpuidle, PMU & Crypto AES (`cpu-info`, `cpufreq`, `cpuidle`, `perf-pmu`, `crypto-aes`):**
   - 8 CPUs (`aarch64`, CPU parts `0x042`/`0x043`), `apple-cpufreq` (`policy0 696000..4056000`, `policy1 744000..2748000`).
   - `cpuidle`: `apple_idle`, `S0=14342->15855`, `S1=13684->18171` across sweep + sleep.
   - PMU: `apple_t8122_pmu` present and `perf stat -e cycles` succeeds.
   - Crypto: 27 AES drivers in `/proc/crypto`; `AF_ALG` `cbc(aes)` + `xts(aes)` encrypt/decrypt roundtrip `PASS`.

5. **SMC, Power, MagSafe, USB-PD, Power Profiles, Kbd Backlight & NVRAM (`smc`, `battery`, `magsafe`, `usb-pd`, `power-profiles`, `kbd-backlight`, `nvram`):**
   - `RTC_DEV=rtc1` (`apple-pmu-rtc`), `15` hwmon devices.
   - `macsmc-ac` (`Mains`, `online=1`), `macsmc-battery` (`Full`, `cap=100`), `tps6598x-source-psy-1-{08,0a,0c}` (`3` Type-C ports, `2` partners).
   - `powerprofilesctl`: `balanced -> power-saver -> balanced`.
   - Keyboard backlight: `max=255`, `0 -> 32 -> 0`.
   - `aurora-nvram read`: `37` NVRAM variables read cleanly.

6. **Wi-Fi, 6 GHz, WoWLAN, Bluetooth, NFC, Sensors, USB, Input & NVMe (`wifi`, `wifi-6ghz`, `wake-on-lan`, `bluetooth`, `nfc`, `sensors-aop`, `usb`, `input`, `nvme`):**
   - `wld0` `UP`/`LOWER_UP` + `ping 10.1.1.240` OK before and after `s2idle` + `deep x2`; `WIFI_6GHZ_CHANNELS=50`; `WoWLAN` enabled (`wake up on magic packet`).
   - Bluetooth `Powered: yes` before and after `deep x2`.
   - NFC `apple-stockholm 4-09`: `NCI 1.0 controller, manufacturer 0x04, firmware 41010160, 0 RF interfaces; parked off`.
   - `IIO_DEVS=6` (`aop-sensors-{als,las,devmotion6,accel,als-temp,gyro}`).
   - USB/Thunderbolt: `6` `dwc3-apple` nodes, `4` USB devices, `2` Thunderbolt domains; NVMe root disk (`APPLE SSD AP0256Z`) healthy.

7. **SEP, Touch ID, Lid Disconnect, ANE & Security (`sep`, `touchid-internal`, `touchid-lid-disable`, `mic-lid-disconnect`, `ane`, `device-security`, `secure-boot`, `boot-attestation`):**
   - `/dev/sep-{attest,bio,bio-rearm,key,pnon}` present; `aurora-sep.service=active`; `fprintd-list user` reports enrolled `Apple secure enclave fingerprint sensor (press)` (`2` prints).
   - Lid switch (`uinput` `SW_LID 0 -> 1 -> 0` under `systemd-inhibit`): `FPRINT=1->0->1`, `MIC=2->1->2`.
   - `/dev/accel/accel0` present.
   - `fwupdmgr security --force`: Secure Enclave driver Found, Stage 1 manifest hash Found, fwupd plugins Untainted, Linux kernel Untainted; `BOOT_MEAS=5`, `LOCKDOWN=[none] integrity confidentiality` (Stage 2 signature / UEFI Secure Boot remain disabled -> `secure-boot` & `boot-attestation` stay `partial`).

8. **Audio & Microphones (`mics`, `speakers` silent check only):**
   - Quiet-hours compliant: no built-in speaker playback performed. `speakerguardd-v2.service` `active`, `0` errors in journal; PipeWire `sgv2.speaker.j615`/`sgv2.sense.j615` filter active (`speakers` stays `partial` pending authorized playback window).
   - Microphones: `AppleJ615Mic` (`hpai` + `lpai`) present; `arecord -D plughw:0,0 -f S16_LE -r 48000 -c 2 -d 1` captured `192044` bytes cleanly.

9. **Camera & Media Accelerators (`camera`, `video`, `av1`, `video-enc`, `jpeg`, `prores`, `scaler`):**
   - Camera (`FaceTime HD Camera`, `platform:2a4000000.isp`, `/dev/video0`): 10-frame MMAP capture **pre-deep and post-deep** succeeded (`31104000` bytes each).
   - **AVE hardware video encode (`video-enc`, `/dev/video15`, `/dev/video16`):**
     - `ffmpeg` `h264_v4l2m2m` 720p30: `68531` bytes PASS; `hevc_v4l2m2m` 720p30: `32400` bytes PASS.
     - GStreamer `v4l2h264enc` 1080p30 (`515996` bytes PASS) and `v4l2h265enc` 1080p30 (`620125` bytes PASS).
   - **AVD hardware video decode (`video`, `av1`, `/dev/video12`):** `v4l2slh264dec` PASS, `v4l2slh265dec` PASS, `v4l2slav1dec` PASS.
   - **Apple Scaler/CSC (`scaler`, `/dev/video19`):** `v4l2convert` 640x360 -> 384x216 NV12 (`1866240` bytes PASS).
   - **Apple JPEG (`jpeg`, `/dev/video10..11`, `/dev/video13..14`):** `v4l2jpegenc` + `v4l2jpegdec` NV12 PASS.
   - **Apple ProRes (`prores`, `/dev/video17..18`):** `apple-prores` encoder/decoder devices present and active.

10. **Suspend & Deep Sleep (`s2idle`, `deep-sleep`):**
    - Sweep boot: `SUSPEND_BEFORE=0/0` -> `s2idle` (`1/0`) -> `deep #1` (`2/0`) -> `deep #2` (`3/0`, `DEEP_ENTRY_COUNT=2`); follow-up boot: `deep` (`1/0`, `DEEP_ENTRY_COUNT=1`).
    - Post-deep: `eDP-1` `connected/enabled/dpms=On`, `wld0` `UP/LOWER_UP` + `ping` OK, Bluetooth `Powered: yes`, `aurora-sep.service=active`, `/dev/video0` 10-frame MMAP capture `31104000` bytes, `0` failed units, `0` kernel faults.

11. **Benchmarks (`bench-cpu`, `bench-gpu`):**
    - `profile=balanced`, `SELinux=Enforcing`, `FAILED_PRE=0`, `FAILED_POST=0`, `DMESG_FAULTS=0`.
    - Geekbench 6.7.1 CPU: https://browser.geekbench.com/v6/cpu/19625839
    - Geekbench 6.7.1 Vulkan (`Apple M3 (G15G C0)`, Borealis): https://browser.geekbench.com/v6/compute/7023839
    - Geekbench 6.7.1 OpenCL (`rusticl`, `27.0.0-devel git-ede6b1ff5d`, 10 CU): https://browser.geekbench.com/v6/compute/7023842

Lab traces: `traces/boot/20261222-j615-7.3.0-84-sweep/{upgrade,sweep-84,followup-84}.log`, `traces/perf/20261222-j615-84-bench/run.log`.
