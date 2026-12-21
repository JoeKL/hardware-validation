# J615 `7.3.0-79` Benchmarks & Boot-Security Refresh (2026-12-22)

- **Host:** `j615` (MacBook Air 15" M3, `apple,j615`, `T8122`, FW `27.2`)
- **Kernel & Stage 2:** `7.3.0-79.fc45.aurora.aarch64` (`5d87fa79150a`, saved default, unmodified cmdline, `boot_id=8fa343ba-baad-4c03-b8b0-f342ab2d9ab5`), Stage 2 `dev-8785b07e4bf4`
- **Profile / Health:** `platform-profile=balanced`, SELinux `Enforcing`, `0` failed units, `0` kernel/GPU/DART faults.

## Results

- `bench-cpu`: **PASS** — Geekbench 6.7.1 CPU: https://browser.geekbench.com/v6/cpu/19624233 (`0` faults)
- `bench-gpu`: **PASS** — Geekbench 6.7.1 Vulkan (`Apple M3 (G15G C0)`, Borealis): https://browser.geekbench.com/v6/compute/7023429; OpenCL (`rusticl`, 10 CU): https://browser.geekbench.com/v6/compute/7023431 (`0` faults)
- `secure-boot`: **PARTIAL** — `5` measurements present in `/proc/device-tree/chosen/aurora,boot-security/measurement@0..4`, `lockdown=[none]` (enforcement rollout tracked in `aurora-platform#57`)
- `boot-attestation`: **PARTIAL** — `/dev/sep-attest` character device present with `5` boot measurements (verifier rollout tracked in `aurora-platform#57`)

Lab trace: `traces/perf/20261222-j615-79-bench/run.log`.
