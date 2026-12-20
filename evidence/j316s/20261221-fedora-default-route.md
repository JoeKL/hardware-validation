# J316s default speaker output on Fedora 45

On 21 December 2026, after the M1 Pro returned to its saved installation, the active Wayland user session selected the protected speakerguardd v2 output. The raw speaker device stayed internal. This checks the default on an already provisioned system. The [startup stress test](https://github.com/aurora-silicon/speakerguardd/issues/415) and audible playback remain open.

The system ran firmware 27.2, Linux `07adaadd88ab` (`7.3.0+`), Aura Stage 2 `dev-8785b07e4bf4` and U-Boot `5c0d5fe1a222`. The kernel image SHA-256 starts with `8797f7419806` and the Stage 2 image with `0096324e9263`. Packages included speakerguardd-v2 0.75 (`b9a33b4ca07f`), aurora-audio 4.1-26, PipeWire 1.6.11-1.fc45.aurora5 and WirePlumber 0.5.19-1.

I checked the active seat with `loginctl`, inspected `@DEFAULT_AUDIO_SINK@` with `wpctl`, and compared the result with the sink nodes in `pw-dump`.

| Node | Media class | Session priority | Default |
| --- | --- | ---: | --- |
| sgv2.voicing.j316 | Audio/Sink | 1000 | Yes |
| sgv2.speaker.j316 | Audio/Sink/Internal | 0 | No |
| sgv2.hold.j316 | Audio/Sink/Internal | 0 | No |
| alsa_output.platform-sound.RawSpeakers | Audio/Sink/Internal | 0 | No |

`speakerguardd-v2.service` was active and running. The boot ID stayed unchanged, SELinux was enforcing, and there were zero failed units before and after the check. No audio stream was opened. The [previous b23 check](20261218-b1-sweep-b06c27f1.md) covers a separate trial boot.
