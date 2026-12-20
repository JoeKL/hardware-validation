# J316s Touch ID restore on the saved default

21 December 2026 · M1 Pro 16-inch, system firmware 27.2, Fedora 45 saved kernel 7.3.0+ (07adaadd88ab), Aura Stage 2 dev-8785b07e4bf4, Stage 1 1.0.0b20-179. Read-only checks over ssh, about 20 minutes after a normal boot of the saved entry. No reboot, no package changes, no finger on the sensor.

| Check | Result |
|---|---|
| `aurora-sep-ready.service` | active (exited), status 0: "Touch ID is ready after 0 s: the enrolled fingerprints are restored; matching is usable" |
| SEP bring-up | ready in 3745 ms, 12 endpoints, key store open; xART "using explicit OS identity" (saved command line carries the `apple_sep.os_uuid_hi/lo` pair) |
| `LOAD_CATACOMB` master / owner / user | status 0 / 0 / 0, each restore outcome `Restored` |
| Enclave identities | 0 before cold-match preparation, 3 after Catacomb restore, 3 after sensor registration and device-view sync |
| fprintd | 1 device ("Apple secure enclave fingerprint sensor (press)"), user ryan has 2 enrolled prints |
| `/boot/efi/aurora/sep-os-identity` | absent (this ESP predates the b23 mirror) |
| Packages | update-aura 20261124-6, aurora-sep 1-37 installed; the repo offers update-aura 20261124-27 and aurora-sep 1-40 |

The 18 December failure (`LOAD_CATACOMB` 0xffffffff, `aurora-sep-ready` failed) happened only under Aura 1.0.0b23 Stage 2 on this pre-b23 ESP, where no `sep-os-identity` mirror existed. The fix is merged as fedora-aurora#911 (update-aura refuses a Stage 2 update without a current identity mirror), #899 and #885 (aurora-sep identity parameter names). It ships in update-aura 20261124-27 and aurora-sep 1-40. Those packages are not yet installed on this Mac, so the b23 path is not re-proven here.

Still open: the b23 path after the package upgrade (mirror written, `LOAD_CATACOMB` status 0 under b23), and a finger match for unlock and sudo, which needs hands.
