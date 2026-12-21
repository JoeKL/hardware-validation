# J615 Hardware Video Encoding (`video-enc`) Verification on Published Fedora 45 Testing (2026-12-22)

- **Host:** `j615` (MacBook Air 15" M3, `apple,j615`, `T8122`, FW `27.2`)
- **Kernel & Stage 2:** `7.3.0-79.fc45.aurora.aarch64` (`5d87fa79150a`, saved default, unmodified cmdline, `boot_id=8fa343ba-baad-4c03-b8b0-f342ab2d9ab5`), Stage 2 `dev-8785b07e4bf4`
- **Published Package (`dnf upgrade` from `aurora` F45 Testing `testing-f45-20261221.8`):**
  - `gstreamer1-plugins-good-1.28.10-2.fc45.aurora2.aarch64` (carries `fedora-aurora#1043`, fixes `linux#7297` `NM12` multi-plane `SIGSEGV`)
  - `gstreamer1-plugins-good-gtk-1.28.10-2.fc45.aurora2.aarch64`
  - `gstreamer1-plugins-good-qt6-1.28.10-2.fc45.aurora2.aarch64`
- **Health:** SELinux `Enforcing`, `0` failed units, `0` AVE/AVD/DART/kernel faults.

## Results (`9/9` AVE Hardware Encodes + `2/2` AVD Hardware Decode Roundtrips PASS)

| Pipeline | Format / Resolution | Output Bytes | Status |
| --- | --- | ---: | --- |
| `v4l2h264enc` | `NV12` `640x360` (30f) | `432,642` | PASS |
| `v4l2h264enc` | `NV12` `1280x720` (30f) | `511,742` | PASS |
| `v4l2h264enc` | `NV12` `1920x1080` (30f) | `515,996` | PASS |
| `v4l2h264enc` | `I420 -> NV12` `1920x1080` (30f) | `518,331` | PASS |
| `v4l2h265enc` | `NV12` `640x360` (30f) | `435,139` | PASS |
| `v4l2h265enc` | `NV12` `1280x720` (30f) | `554,059` | PASS |
| `v4l2h265enc` | `NV12` `1920x1080` (30f) | `620,125` | PASS |
| `v4l2h265enc` | 10-bit `P010_10LE` `640x360` (30f) | `429,927` | PASS |
| `v4l2h265enc` | 10-bit `P010_10LE` `1920x1080` (30f) | `577,092` | PASS |
| `v4l2slh264dec` (roundtrip) | `1920x1080` 8-bit NV12 (30f) | `93,312,000` (exact) | PASS |
| `v4l2slh265dec` (roundtrip) | `1920x1080` 10-bit P010 (30f) | `186,624,000` (exact) | PASS |

Lab trace: `traces/codec/20261222-j615-79-video-enc-published/run.log`.
