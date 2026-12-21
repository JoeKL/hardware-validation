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

## 44-89: the 44-88 inset was too large

44-76 to 44-88 moved the bar in by the whole corner radius. 44-89 (fedora-aurora#1034) uses the radius less half the bar
height, so the gap is even all round the corner. Menu open, same boot (linux 7.3.0+), nothing behind the corner:

| Mac | Scale | Before | 44-89 |
| --- | --- | ---: | ---: |
| M5 Pro 14-inch OLED (K114s) | 200 % | 68 (44-88) | 20 |
| M5 Pro 14-inch OLED (K114s) | 150 % | 67 (44-88) | 19 |
| M5 Pro 14-inch OLED (K114s) | 100 % | 65 (44-88) | 17 |
| M4 Pro 16-inch LCD (J616s) | 200 % | 6 (44-72, no inset) | 8 |
| M4 Pro 16-inch LCD (J616s) | 100 % | 3 (44-72, no inset) | 5 |

These rows loaded the extension from the 44-89 CI package as a user copy.

2026-12-22, K114s, Fedora 44, signed 44-89 installed from the repository: the same 20, 19 and 17 px. Login screen, idle icons:
46 px (94 with 44-88).

Ubuntu 26.04.1 on the same Mac, package version 1: the extension does not load (missing GUdev typelib, ubuntu-aurora#38), so the
login screen keeps the stock position, 32 px.
