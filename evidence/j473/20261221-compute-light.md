# J473 Vulkan compute.light on 21 December 2026

**The M2 mini was faster on drm/aurora at depths 1 and 4, about level at 16, and 0.5% slower at 64.** Depth 64 was slower in all four Kit comparisons. Depth 16 went both ways. These trials covered compute.light only and repeat the [J413 measurement](../j413/20261221-compute-light.md).

Both firmware 27.2 trials used [5bfad0df](https://github.com/aurora-silicon/linux/commit/5bfad0dfa605894827e469b224fe379cecf05493), the same kernel and initramfs, Aura 1.0.0b23 and private [Mesa 64e8a270](https://github.com/aurora-silicon/mesa/commit/64e8a270a70550f285b059c0f15790ddab4cf34b). The Asahi trial ran first, at 14:33, and the Aurora trial at 15:37 AEDT. The boot entries differed only by the two driver selection flags. The command, the three executables and their order match the J413 page.

The table uses only the original Kit 6R executable and reports the median of four process medians in µs per submission. Ratios above one favor Aurora.

| Queue depth | Asahi | Aurora | Asahi / Aurora | Four paired ratios |
|---|---:|---:|---:|---:|
| 1 | 312.2714 | 85.2342 | 3.66369× | 2.71031–4.54041 |
| 4 | 52.2489 | 49.9127 | 1.04681× | 1.03945–1.07030 |
| 16 | 42.0259 | 42.1763 | 0.99643× | 0.99455–1.00831 |
| 64 | 41.9155 | 42.1409 | 0.99465× | 0.99245–0.99644 |

## Where the timing changed

Aurora minus Asahi in µs per complete interval from the instrumented rebuild, averaged across four orders. Negative values favor Aurora.

| Depth | Record | Submit | Wait | Remaining | Total |
|---|---:|---:|---:|---:|---:|
| 16 | −2.83492 | −11.81016 | +14.57771 | −0.10546 | −0.17283 |
| 64 | −2.23911 | −10.12881 | +12.63857 | −0.06839 | +0.20226 |

Aurora spent less time recording and submitting and more time in the host wait. The wait includes host scheduling and waiting for the oldest submission, so these intervals cannot isolate GPU idle time. One boot per driver leaves boot order as a possible influence.

Both trials returned to the saved Fedora -79 kernel with the packaged Stage 2 hash fde7e3bd unchanged, an empty next entry, SELinux enforcing and zero failed units. No access denials were logged on either boot.
