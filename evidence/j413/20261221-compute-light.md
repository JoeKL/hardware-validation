# J413 Vulkan compute.light on 21 December 2026

**The M2 Air was faster at depths 1 and 4 and slower at 16 and 64 in all four Kit comparisons.** The [full scorecard](20261221-5bf-paired.md) remains provisional. These trials covered compute.light only. GPU status remains partial with [open synchronization failures](https://github.com/aurora-silicon/linux/issues/7187).

Both firmware 27.2 trials used [5bfad0df](https://github.com/aurora-silicon/linux/commit/5bfad0dfa605894827e469b224fe379cecf05493), identical kernel and initramfs hashes, Aura 1.0.0b23 and private [Mesa 64e8a270](https://github.com/aurora-silicon/mesa/commit/64e8a270a70550f285b059c0f15790ddab4cf34b). The Asahi trial ran first. The one-shot boot entries differed only by the two driver selection flags. Each boot verified 4,096 GL pixels and 65,536 Vulkan bytes before and after all 12 processes.

The single-queue command was `gpubench-vk --test compute.light --depths 1,4,16,64 --warmup-ms 250 --runs 5 --run-ms 200 --timestamps on --verify`. Each process verified its own output. Four groups used the original Kit 6R executable, an unchanged [b7c2c20 rebuild](https://github.com/aurora-silicon/gpubench/commit/b7c2c2028f2fa0ff0b589d2fe5c4e3e90a4fc78c) and a local instrumented rebuild. Order was Kit/control/measured, measured/control/Kit, Kit/measured/control, control/measured/Kit. The table uses just the Kit executable and reports the median of four process medians in µs per submission. Ratios above one favor Aurora.

| Queue depth | Asahi | Aurora | Asahi / Aurora | Four paired ratios |
|---|---:|---:|---:|---:|
| 1 | 316.7081 | 86.7309 | 3.65162× | 3.59006–3.75817 |
| 4 | 54.0176 | 51.0987 | 1.05712× | 1.05127–1.07047 |
| 16 | 41.8586 | 42.2253 | 0.99131× | 0.98996–0.99517 |
| 64 | 41.7406 | 42.2476 | 0.98800× | 0.98747–0.98831 |

## Where the timing changed

The rebuilds also showed the two losses in every order. At these depths the largest measured/control difference on either driver in an adjacent pair was 0.38%. At depth 1 on Asahi it reached 33.23%. The instrumented run accounted for 278,593 Asahi and 313,942 Aurora primary completions across 80 windows each. The first completion in each window establishes its starting time.

The table shows Aurora minus Asahi in µs per complete interval, averaged across four orders. Each row adds the recording, submit, wait and remaining time. Negative values favor Aurora.

| Depth | Record | Submit | Wait | Remaining | Total |
|---|---:|---:|---:|---:|---:|
| 16 | −2.13863 | −8.36826 | +10.86764 | −0.07385 | +0.28690 |
| 64 | −2.06964 | −8.71302 | +11.29711 | −0.03850 | +0.47596 |

Aurora spent less time recording and submitting. Extra time in the host wait outweighed the savings in each comparison. The wait includes host scheduling and waiting for the oldest submission. These intervals cannot isolate GPU idle time. One boot per driver leaves boot order as a possible influence.

Both trials returned to the saved Fedora -78 kernel with the original packaged Stage 2 hash b9b1b484, an empty next entry, SELinux enforcing and zero failed units. The same hostnamed unlink denial appeared on both boots.
