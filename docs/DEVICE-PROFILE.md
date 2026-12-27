# Device profile

Measured on one unit on 2026-12-26 under stock Android, before flashing.
Partition data was read with root access.

| Item | Value |
|---|---|
| Model, platform | `Q10`, `MT6878`, project `k6878v1_64_pre` |
| Firmware | `Q10_V1.0_B_KS_P0045_PTF_WiFi_Z6128_20260413` |
| Kernel | `6.1.25-android14-11-maybe-dirty` |
| Memory | 8 GiB |
| Storage | 256 GB; Android `/data` is about 228 GiB |
| Main UFS unit | 73 partitions, `sdc1` to `sdc73` |
| Active slot | `_a` |
| Bootloader | Unlocked |
| Display | 1080×1620, 60 Hz |
| GPU | Mali-G615 MC2, with `/dev/mali0` and `/dev/dri/card0` |

The firmware name says 6+128, but the hardware is 8+256.

## Partitions

| Partition | Start (512-byte sectors) | Address |
|---|---|---|
| `boot_a` | 1363968 | `0x29a00000` |
| `init_boot_a` | 1626112 | `0x31a00000` |
| `userdata` | 21397504 | `0x28d000000` |

- All 73 names and their order match the scatter file. The first 70 also match in
  address and size. `userdata` starts at the same address but is larger here:
  477888448 sectors.
- `boot_b`, `init_boot_b` and `vbmeta_b` are empty, so switching slots does not
  bring Android back.
- The kernel in this unit's stock `boot_a` is byte-identical to the one in the
  v2026.12.06 release.
