# Keyboard initialization on the saved J316s boot

On 21 December 2026 at 01:02 AEDT I checked the M1 Pro 16-inch running Fedora 45, firmware 27.2, Linux `7.3.0+` (`07adaadd88ab`), Aura `dev-8785b07e4bf4` and [U-Boot 5c0d5fe1a222](https://github.com/aurora-silicon/u-boot/commit/5c0d5fe1a222edac2ffad2face9c720a443b7c06). The boot ID began with `f4da4c69` and stayed the same throughout. The kernel and Stage 2 SHA-256 prefixes were `8797f7419806` and `0096324e9263`.

I counted names in the live device tree under `bootstage/*/name`, then compared keyboard-capable input paths in sysfs with the kernel journal for this boot. The probe checked the Enter, A, Z and Space capability bits and event node presence. It read no input events.

| Observation | Count |
| --- | ---: |
| Bootstage names | 6 |
| `main_loop` | 1 |
| `efi_install_fdt` | 1 |
| `spikbd stdin` | 0 |
| `usb_kbd` | 0 |
| Linux Apple SPI Keyboard registrations | 2 |
| Live SPI keyboards | 1 |
| Journal registrations matching the surviving path | 1 |
| Live USB keyboards | 0 |

The surviving SPI keyboard was `input5` on `spi2.0`, bus `001c`, with an event node. Both snapshots matched. SELinux was enforcing, zero units failed, and the saved boot was successful with no next entry.

**Internal remains partial.** This U-Boot predates the [SPI selection marker](https://github.com/aurora-silicon/u-boot/pull/140). Linux registration alone leaves bootloader initialization unverified. Repeat on a build with the marker and check that it precedes `main_loop` on the same boot.

**USB remains untested.** No wired keyboard was present at observation time. The installed U-Boot also predates the [USB registration marker](https://github.com/aurora-silicon/u-boot/pull/139). Record the wired route before boot, check `usb_kbd` before `efi_install_fdt`, and match the Linux keyboard on that boot. Track direct and dock connections in [#164](https://github.com/aurora-silicon/hardware-validation/issues/164). Neither observation establishes menu navigation.
