# GNOME status pill and rounded display corners, 2026-12-21

M5 Pro 14-inch OLED (K114s), Fedora 44, GNOME Shell 50.6, linux 07adaadd88ab, no reboot.
Gaps are native pixels from the right panel edge to the nearest lit pixel, read from the DRM scanout.

| aurora-gnome-topbar | Where | Gap | Lit pixels behind the 62 px corner |
| --- | --- | ---: | ---: |
| 44-72 | greeter, pill hovered | 6 | 7 |
| 44-72 | greeter | 32 | 0 |
| 44-88 | greeter | 94 | 0 |
| 44-88 | desktop, 200 %, icons | 88 | 0 |
| 44-88 | desktop, 150 %, menu open | 67 | 0 |
| 44-88 | desktop, 100 %, menu open | 65 | 0 |

The kernel already reported `corner_radius 62 62 62 62`. The old extension did not read it; the inset arrived in 44-76.
The corner is modelled as a circle. The menu-open state at 200 % was not captured on this Mac.

Control, M2 Air 13-inch (J413, 34 px corners), Fedora 45, GNOME Shell 51.2, 44-88, menu open: 40 px at 200 %,
39 px at 133 %, 37 px at 100 %, nothing behind the corner.
