# J316s: linux#7375, compute queue stall (linux#7359)

- **Machine:** MacBook Pro 16-inch M1 Pro (`apple,j316s`, T6000, G13S, two GPU clusters), firmware 27.2.
- **Commit tested:** `baf68fd600ef9a4f54c7e8ee051d442b2fc171ef` (linux#7375 head, kernel 7.4.0-aurora-ci, [CI build](https://github.com/aurora-silicon/linux/actions/runs/50939777651)), drm_aurora, Mesa `f8eb5f18d799`.
- **When:** 2026-12-22 12:34 to 12:41 AEDT, one one-shot boot, silent.
- **Result: PASS.**

| Test | Result |
|---|---|
| Vulkan CTS `memory_model.write_after_read` list from linux#7359 (6,000 cases), 8 processes, 2 runs | 1,573 pass, 4,427 not supported, 0 fail each time |
| First 960 cases of that list, 8 processes, 8 runs | 288 pass, 672 not supported, 0 fail each time |
| gpubench `compute.starve`, 25 s | pass, 0 errors |
| gpubench `compute.long`, 25 s | pass, 0 errors |
| Kernel log | 0 GPU faults, 0 GPU errors, 0 stall warnings, 0 SELinux denials |

Without the change, the 960-case list faulted in 11 of 18 runs on this Mac (`Tier 3 ChannelError: err=1 pipe=2`), on test builds of main `267df12a7813`.

**Cost:** beside another program's 0.4 s compute jobs, the longest wait of a short job was 3.56 s, against 0.91 s on a test build without the change. One run each.

**Not covered:** M1 Max and M1 Ultra, which get the same change. Display, sleep and desktop use were not part of this row.

The Mac returned to its saved system: boot files unchanged, Enforcing, 0 failed units.
