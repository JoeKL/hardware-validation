# J316s: linux#7423, one compute queue on M1 Pro (linux#7359)

- **Machine:** MacBook Pro 16-inch M1 Pro (`apple,j316s`, T6000, G13S), firmware 27.2.
- **Commit tested:** `cee774a5db8e95967fc010205d33b295628dd1ea` (linux#7423 head, kernel 7.4.0-aurora-ci, [CI build](https://github.com/aurora-silicon/linux/actions/runs/50972146003)), drm_aurora, Mesa `f8eb5f18d799`.
- **When:** 2026-12-22 15:59 to 16:05 AEDT, one one-shot boot, silent, offscreen.
- **Result: PASS for the crash and for drawing.** Short compute jobs are slower beside long ones, see below.

| Test | Result |
|---|---|
| Vulkan CTS `memory_model.write_after_read` list from linux#7359 (6,000 cases), 8 processes, 2 runs | 1,573 pass, 4,427 not supported, 0 fail each time |
| First 960 cases of that list, 8 processes, 8 runs | 288 pass, 672 not supported, 0 fail each time |
| Drawing beside another program's 0.4 s compute jobs, 4 runs of 12 s | 1,031 to 1,042 frames/s, longest pause 289 to 290 ms |
| Short compute jobs beside the same long jobs | 2.5 to 2.6 per second |
| Kernel log | 0 GPU faults, 0 GPU errors, 0 stall warnings, 0 SELinux denials |

**For comparison, same Mac and Mesa, same day, other boots:** drm/aurora on main draws 994 to 1,165 frames/s with the same pauses, runs 1,070 to 1,215 short compute jobs per second, and faults on the 960-case list in 9 of 21 runs. drm/asahi draws 2.5 frames/s and runs 2.6 to 2.7 short jobs per second.

The drawing program checks the pixels of one frame, then only renders. On a diagnostic kernel a counter confirmed 12,000 to 14,000 render jobs per run for the same program.

**Not covered:** a desktop session, display, sleep, compute jobs longer than 3 s, and any other M1 chip.

The Mac returned to its saved system: boot files unchanged, Enforcing, 0 failed units.
