# MacBook Pro 14" M5 Pro OLED (`k114s`): Beta 3 kernel, 22 Dec 2026

Installed Ubuntu 26.04.1, stub 27.2, GNOME 50.1, Mesa 27.0.0~devel `5670561c`, GPU driver `drm_aurora`. DisplayPort monitor and a Thunderbolt enclosure attached. Everything silent.

## Builds

- **Stock:** Ubuntu `7.3.0-28`, Linux `9a11280f695c`.
- **Fixed:** `9a11280f695c` + linux#7372 (restart) + linux#7380 (sleep). The final Beta 3 kernel is `287804b7286c`; it adds only a MacBook Neo Wi-Fi change to these. Some rows also had linux#7386, which never acted.

## Results

- **Restart (`reboot`):** stock leaves the firmware's crash counter at 16 after an ordinary restart (linux#7370). Through the SMC: 25 of 25 restarts, then 16 of 16 with the linux#7372 driver, counter 0 every time, 60 to 63 s each. Full fixed kernel: counter 0 on all 6 boots read.
- **Deep sleep (`deep-sleep`):** stock ends with both screens black on the first sleep, 2 of 2 boots (linux#7374). Fixed: 24 of 24 sleeps, 18 with a radio wake that has to go back to sleep, 10 of them with a full GPU load; 6 of 6 first sleeps after a boot.
- **After sleep (`wifi`, `bluetooth`):** 4 of 4 checks: 3 of 3 pings, Bluetooth on and finding 24 to 25 devices, both screens on, 0 failed units.
- **Load (`gpu`):** 31 min 40 s under GNOME and 31 min under Hyprland with Chrome and Electron apps on the stock kernel: 0 resets, 58 of 58 and 419 of 419 graphics runs finished, 0 GPU faults (linux#7199, not reproduced).
- **Boot (`boot`):** aura Stage 2 `1.0.0b23.1` from the Ubuntu package: installed, one restart, committed, 0 failed units.

- **Published hotfix (Ubuntu `7.3.0-30`, Linux `94f58732cb79`), updated from the live feed:** boots with 0 failed units, 6 of 6 deep sleeps (4 with the radio wake), Wi-Fi and both screens back each time, crash counter 0 after an ordinary restart.
- **Hyprland in the real Omarchy trial image** (kernel 7.3.0-1-87, Mesa `5670561c`): 31 min of load, 0 resets, 419 of 419 video runs.

- **First update (Ubuntu `7.3.0-31`, Mesa `ede6b1ff5d1`), from the live feed onto the installed system:** restart, 0 failed units, crash counter 0, 3 of 3 deep sleeps, Wi-Fi, Bluetooth, both screens and 3D fine afterwards.
- **Released images started twice each from a file:** Omarchy 50982352229 (27.6 and 92.0 s; the second start includes one-time set-up) and Fedora GNOME 50980384784 (20.0 and 18.6 s), 0 failed units.
- **Notch setting (`notch`):** `aurora-control` 1.0-1 from the public Ubuntu feed hides and shows the area beside the pill (3024x1890 and 3024x1986), 4 of 4, and the choice survives a restart.

## Not covered

An SD card in the reader, wakes by lid or keyboard, and speakers.
