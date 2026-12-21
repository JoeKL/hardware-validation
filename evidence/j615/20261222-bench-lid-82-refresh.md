# J615 `7.3.0-82` Benchmarks & Lid-Disconnect Refresh (2026-12-22)

- **Host:** `j615` (MacBook Air 15" M3, `apple,j615`, `T8122`, FW `27.2`)
- **Kernel & Stage 2:** `7.3.0-82.fc45.aurora.aarch64` (`9a11280f695c`, saved default, unmodified cmdline, `boot_id=4b6aa471-51ef-43f1-a283-fa9f487e9bff`), Stage 2 `dev-8785b07e4bf4`
- **Mesa:** `27.0.0-15.fc45.aurora.aarch64` (`Mesa 27.0.0-devel git-5670561c7f`)
- **Profile / Health:** `platform-profile=balanced`, SELinux `Enforcing`, `0` failed units, `0` kernel/GPU/DART faults (`DMESG_FAULTS=0`).

## Results

- `touchid-lid-disable`: **PASS** — `uinput` `SW_LID 0 -> 1 -> 0` under `systemd-inhibit`: `FPRINT=1->0->1`
- `mic-lid-disconnect`: **PASS** — `uinput` `SW_LID 0 -> 1 -> 0` under `systemd-inhibit`: `MIC=3->1->3` (internal mic array disconnected while lid closed and restored on open)
- `bench-cpu`: **PASS** — Geekbench 6.7.1 CPU: https://browser.geekbench.com/v6/cpu/19625099 (`0` faults)
- `bench-gpu`: **PASS** — Geekbench 6.7.1 Vulkan (`Apple M3 (G15G C0)`, Borealis): https://browser.geekbench.com/v6/compute/7023644; OpenCL (`rusticl`, `27.0.0-devel git-5670561c7f`, 10 CU): https://browser.geekbench.com/v6/compute/7023647 (`0` faults)

Lab trace: `traces/perf/20261222-j615-82-bench/run.log`.
