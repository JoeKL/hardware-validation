# Saved Fedora return and input registration on J316s

On 21 December 2026 after the [GPU command pool timeout](20261221-fedora-gpu-pool.md), the M1 Pro returned to the saved Fedora 45 installation with a plain supervised reboot. The new boot was available at 02:14:27 AEDT. The peer tether responded before the reboot and no tether reset was necessary. The recovery timer was consumed and acknowledged.

| Check | Before and after reboot |
| --- | --- |
| Linux | 7.3.0+ [07adaadd88ab](https://github.com/aurora-silicon/linux/commit/07adaadd88abfb8a267ce1dbe38487df10395319), kernel image SHA-256 prefix 8797f7419806 |
| Stage 2 | Aura dev-8785b07e4bf4, image SHA-256 prefix 0096324e9263, U-Boot 2026.07-g5c0d5fe1a222 |
| Firmware | System and OS 27.2 |
| Boot environment | Saved aurora-ref-7.3.0+, success 1 and no next entry |
| System | SELinux enforcing, zero failed units |

The boot ID changed. Independent checks at 02:15 and 02:16 confirmed the new boot and the same image digests. The GPU initialized without another command pool timeout in that interval. [Linux #7122](https://github.com/aurora-silicon/linux/issues/7122) remains open. The workload was not repeated.

## Linux input devices

At 02:16:53 two sysfs snapshots matched each other and the boot journal. The Apple SPI keyboard, trackpad and Force Click each had one active event character device under the bound apple-spi driver at 39b10c000.spi. The keyboard registered twice over the boot, with one registration matching its live path. The SMC power/lid device had one event node and a matching journal entry. No DART fault was logged. This checks Linux registration only. Physical keys, pressure and preboot input need separate checks.

The broader journal check flagged nine lines, including AOP, DCP, EDAC and two SPI4 messages. The separate 39b110000.spi controller reported a missing bus clock and failed to probe with -2. It remained unbound. The [panel controller](https://github.com/aurora-silicon/linux/blob/07adaadd88ab/arch/arm64/boot/dts/apple/t600x-j314-j316-control.dtsi#L17-L25) is on SPI4. [Keyboard and trackpad transport](https://github.com/aurora-silicon/linux/blob/07adaadd88ab/arch/arm64/boot/dts/apple/t600x-j314-j316.dtsi#L544-L552) uses SPI3. The same separation was observed [on December 16](20261216-9259190d-272-deep-sleep-diag.md).

At 02:19:43 the running kernel command line named the saved vmlinuz. The graphical target and GDM service were active with one GNOME Shell process. This confirms graphical startup on the headless host. No display was attached for frame pacing or cursor testing. Only the reboot path was exercised here. Power-off and watchdog behavior were outside this run.

## Firmware-controlled trackpad

At 10:19 AEDT the [Fedora 45 control center test](https://github.com/aurora-silicon/fedora-aurora/pull/962#issuecomment-7896656393) ran on the saved 7.3.0+ boot above. The test used [build 50686443500](https://github.com/aurora-silicon/fedora-aurora/actions/runs/50686443500) at e946930365b2. SELinux was enforcing. The installed control center and filesystem RPMs passed verification.

On J316s the driver reported `haptic_press=N`. Reading either click setting and requesting firm pressure or F13 each returned “Firmware controls clicks” with status 1. The click level, keycode and threshold remained unchanged. The helper left neither a saved level nor a module override. No SELinux denials were recorded. The original 51.1 aurora8 packages were restored and verified. The package test regenerated the initramfs twice, including once after restoration. J316s stayed on the same boot.

This checks how the helper handles a firmware-controlled trackpad. It does not verify the panel UI, physical click response or a boot with the rebuilt initramfs.

## Restored boot image

At 10:42 AEDT a second read-only check verified the original 51.1 aurora8 control center and filesystem packages. The live driver still reported haptic_press=N. Neither the saved click level nor the module override existed. The rebuilt 7.3.0+ initramfs contained init and 1,919 modules for that release, including one hid-magicmouse module and no 90-aurora-trackpad.conf.

The image SHA-256 was f998872ee56f14ac0505c0980f35ea4b367d61cad83360ad0503ef441bd97dac before and after the [graphics control](20261221-private-cts.md). The saved kernel, Stage 2 and GRUB configuration hashes matched their earlier values. These checks ran before any restart.

## After the restart

At 10:51 AEDT the M1 Pro was back on the saved 7.3.0+ boot after the [private GPU diagnostic](20261221-295-private-diagnostic.md). The rebuilt initramfs still matched f998872ee56f. The saved entry reported success, the next entry was empty, SELinux was enforcing and no system units had failed.

Two sysfs samples found one live event node each for the SPI keyboard, trackpad, Force Click and SMC power/lid input. Each path matched the boot journal. SPI4 still failed to probe independently. The restored control center packages passed RPM verification, haptic_press remained N, and the saved level and module override were absent. No physical click or keystroke was tested.

The default desktop used the installed mesa-aurora-dri-drivers 26.3.0-46 and Xwayland 24.1.15. GLX reported acceleration and OpenGL 4.6 on Apple M1 Pro (G13S C0). A client in the desktop user session selected the EGL X11 platform, initialized EGL 1.5 and created an offscreen 4 × 4 RGBA8 buffer. The GLES 3.2 renderer was Apple M1 Pro on Mesa e186063e44. All 16 pixels matched after each of two clears, magenta then green. No Mesa overlay was active.

This confirms that the installed client can initialize and render on the saved driver. [The desktop failure on aurora-agx](https://github.com/aurora-silicon/hardware-validation/issues/295) still needs a separate check on the updated system stack.
