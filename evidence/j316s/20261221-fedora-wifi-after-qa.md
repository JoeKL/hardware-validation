# M1 Pro Wi-Fi on the saved Fedora installation

At 01:17 AEDT on 21 December 2026, after the Debian minimal QA run returned the J316s to Fedora 45, the Wi-Fi gateway answered all three ICMP requests bound to `wld0`.

The Mac was on firmware 27.2 with Linux `7.3.0+` ([07adaadd88ab](https://github.com/aurora-silicon/linux/commit/07adaadd88abfb8a267ce1dbe38487df10395319)), Aura Stage 2 `dev-8785b07e4bf4` and U-Boot `5c0d5fe1a222`. The kernel and Stage 2 image SHA-256 prefixes were `8797f7419806` and `0096324e9263`.

I selected the network device bound to `brcmfmac` at PCI address `0000:01:00.0`. The first probe stopped before ping because the route query returned no matching device field. I read the full IPv4 default route list and selected the gateway for `wld0` by its explicit device field. It was the sole default route, with metric 600. I ran `ping -4 -n -I wld0 -c 3 -W 2` against that gateway. The gateway and PCI device were unchanged afterwards.

| Observation | Value |
| --- | --- |
| Association | 5785 MHz, −70 dBm |
| TX / RX link rates | 400 / 54 Mbit/s |
| Sent / received | 3 / 3 |
| Minimum / mean / maximum round trip | 5.302 / 5.900 / 6.307 ms |

The boot ID and image hashes stayed the same. SELinux was enforcing, the saved boot had succeeded, there was no next entry and no units had failed. The suspend success counter was zero.

This measures connectivity on the saved boot. The [December 18 mixed sweep](20261218-b1-sweep-b06c27f1.md) recorded post-wake Wi-Fi association and an unbound ping on a separate kernel. The [PCIe trial](20261218-6738-pcie-deep.md) checked Wi-Fi with a bound ping after each of two deep sleeps.
