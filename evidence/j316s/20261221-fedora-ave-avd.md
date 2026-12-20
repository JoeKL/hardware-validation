# M1 Pro video encode and decode on firmware 27.2

On 21 December 2026 at 01:27 AEDT the J316s encoded 300 synthetic 1080p frames with Apple AVE. AVD decoded all 300 plus 30 VP9 frames. For each bitstream the hardware and software decoders produced the same byte count and SHA-256 digest.

The saved Fedora 45 system ran Linux `7.3.0+` ([07adaadd88ab](https://github.com/aurora-silicon/linux/commit/07adaadd88abfb8a267ce1dbe38487df10395319)), Aura Stage 2 `dev-8785b07e4bf4` and U-Boot `2026.07-g5c0d5fe1a222`. System and OS firmware both reported 27.2. Kernel and Stage 2 image SHA-256 prefixes stayed at `8797f7419806` and `0096324e9263`. The boot ID stayed the same, SELinux was enforcing and no units failed.

| Stream | Raw layout | Frames | Encoded bytes | Decoded bytes per path | Overall / worst frame PSNR (dB) | AVE / AVD samples |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| H.264 Baseline | NV12 | 120 | 6,022,197 | 373,248,000 | 47.6092 / 44.9898 | 168 / 15 |
| HEVC Main | NV12 | 120 | 6,095,064 | 373,248,000 | 51.1300 / 47.8645 | 177 / 14 |
| HEVC Main 10 | P010 | 60 | 3,023,059 | 373,248,000 | 51.4604 / 46.6668 | 95 / 7 |
| VP9 Profile 0 | NV12 | 30 | 36,942 | 93,312,000 | Software source | — / 5 |

## Reproduction and checks

1. Generate each source with FFmpeg 9.0.2 using `testsrc2=s=1920x1080:r=30,format=nv12` or `format=p010le` for Main 10. Limit raw output to the frame counts above.
2. In GStreamer 1.28.9 feed `rawvideoparse` at 1920×1080, 30/1 to `v4l2h264enc` or `v4l2h265enc` with `extra-controls=c,video_bitrate=12000000`. Request `profile=main-10` for P010. Parse to byte stream with access unit alignment. For the VP9 decoder input, convert NV12 to I420 and run `vp9enc deadline=1 cpu-used=8 threads=4 ! webmmux`. Check each stream's dimensions, profile and pixel format with ffprobe.
3. Decode with FFmpeg using `-xerror -hwaccel none` and `-fps_mode passthrough` to the source layout. Compute PSNR against the source from mean squared error across all YUV samples, with peak 255 for NV12 or 1023 for P010 after shifting each 16-bit word right by six. The worst frame has the highest mean squared error.
4. Decode the same streams with GStreamer's matching parser and `v4l2slh264dec`, `v4l2slh265dec` or `v4l2slvp9dec` after demuxing WebM where applicable. Write NV12 or P010_10LE directly. Check sizes against geometry and frame count, then compare the complete raw file hashes.

An initial run warned that the encoder device property was read-only. The numbers above come from the clean repeat with default device selection. Sampling each GStreamer child’s open video descriptors every 15 ms showed only `/dev/video17` (`apple-ave`) during hardware encode and only `/dev/video12` (`avd`) during hardware decode. The counts measure device use. Frame rate is the input setting. No MCTF node appeared in the video device list. This run covers one encoder. The kernel journal during the repeat showed no matching codec, IOMMU, DART or RTKit errors, oopses or panics.

## SHA-256 results

Each decoded digest below matched on both paths.

| Stream | Encoded SHA-256 | Decoded SHA-256 |
| --- | --- | --- |
| H.264 | `c6fd43fce8a8e4b6878d761d7611b13d15f4dbaf582a736c574100e69d6b1bec` | `629a1743102b274c9034bf8429a295c650477f6dfb341246cba0beddc29808c3` |
| HEVC Main | `2ac73b36e1d24051f80f9d01e87f20f10b1629fe2c91086c7791a2fde438e02b` | `4ff27881fb61d7c91041a73e31bf5d1bee8957340f1c43a354a21411ce27d002` |
| HEVC Main 10 | `bd469d2d15aaaf150fab2ad49f0db995c4e23c3585c5724717d109151d119883` | `93d48311427a8b4fcba6c36d6304cc75590464ec8a1267147132ce609adc9bfc` |
| VP9 | `340bb7a9ea8d3673f8c14bafd2b1ed756d26de6ae89a2affedd0a18e09031db2` | `33f56d1c4fdc17858bfc1124d63dd5706b0089aa5a3b6b42d29e5c23aba896c2` |

The pipelines used V4L2 directly, without a Mesa rendering stage. The [saved system inventory](20261221-touchid-saved-sep-ready.md) records the boot firmware. The exit codes follow stream order in the table, omitting software VP9 from AVE.

```json
{"ave_rc":[0,0,0],"avd_rc":[0,0,0,0],"ffmpeg_decode_rc":[0,0,0,0],"matched_frames":[120,120,60,30],"kernel_alert_matches":0,"run_rc":0}
```
