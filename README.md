# KTR2-Linux

Linux for the KT-R2 / Q10 handheld (MediaTek MT6878, Mali-G615), booting into
Steam's gamepad interface.

This is a modified version of
[KTR2-Q10-Steam-Linux](https://github.com/fwz233-RE/KTR2-Q10-Steam-Linux) by
fwz233-RE, who did the port itself. This fork, started in December 2026, adds
fixes found while running release v2026.12.06 on one device.

There are no ready-made images with these fixes. To use them, add the changed
files to the upstream image before flashing, as described in
[Building](docs/BUILD.md#adding-the-fixes-to-the-release-image).

## How it works

The stock Android kernel (GKI 6.1.25) and vendor modules are kept. A custom
initramfs mounts a read-only Ubuntu 24.04 root from the `userdata` partition,
which starts gamescope and the ARM64 Steam client. Vulkan comes from PanVK on
the proprietary `mali_kbase` driver. See [Architecture](docs/ARCHITECTURE.md).

## Changes from upstream

Numbers link to the upstream issue. Except where noted, the fixes have been run
on the device.

| Problem in v2026.12.06 | Change | Issue |
|---|---|---|
| No Wi-Fi networks are found | Correct the calibration helper's file name | [#2] |
| Connecting to a new network crashes NetworkManager | Make `/etc/netplan` writable | [#3] |
| Time zone setting has no effect; Wi-Fi country is fixed to `CN` | Apply and save the time zone, and derive the country from it | [#4] |
| Shutting down from Steam leaves the device on | Create `/run/systemd/seats` | [#5] |
| First setup stops with a failed download | Add the missing SteamOS helpers | [#6] |
| No Wi-Fi after shutting down with USB attached | Reboot once out of charging mode | [#8] |
| Slow boot | Shorten module waits (131 s to 84 s until Steam is usable, one run each) | [#9], in part |

The packaging scripts were updated to include the new files but have not been run.

## Supported hardware

Check the partition table, not the advertised capacity. The release images match
devices with 73 partitions on UFS logical unit 2 (stock firmware `W260413`).
Upstream describes this as the 6+128 model and warns against the 77-partition
8+256 model. The device used for this fork has 8 GB of RAM, 256 GB of storage and the
73-partition layout, and works. See [Device profile](docs/DEVICE-PROFILE.md).

## Status

| | |
|---|---|
| Works on the test device | Display, controls, touch, Wi-Fi, Steam login, shutdown, reboot |
| Reported by upstream, not checked here | Speakers, headphones, Bluetooth audio, suspend, PC games through FEX and Proton |

Known problems:

- The one-click flasher fails with `GPT layout change` ([#1]). Use the method in
  [Flashing](docs/FLASHING.md).
- Touching a text field in Steam does not open the on-screen keyboard ([#7]).
- Shutting down with USB attached turns the device on again. This appears to be
  bootloader behaviour.
- The screen went black once after unplugging USB. The cause is unknown.

## Documentation

- [Flashing](docs/FLASHING.md)
- [Building](docs/BUILD.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Device profile](docs/DEVICE-PROFILE.md)

## Repository layout

| Path | Contents |
|---|---|
| `src/bootstrap/` | Initramfs `init`, its tests, and the device daemons |
| `src/flasher/` | Upstream's Windows flasher (see known problems) |
| `rootfs-overlay/` | Scripts and configuration added to the Ubuntu root |
| `patches/` | gamescope patch and pinned PanVK sources |
| `flash/` | Scatter files and image checksums |
| `tools/` | Build, packaging and verification scripts |

## License

GPL-2.0-or-later. See [LICENSE](LICENSE) and [NOTICE](NOTICE). Third-party
components, vendor modules and firmware keep their own licenses.

[#1]: https://github.com/fwz233-RE/KTR2-Q10-Steam-Linux/issues/1
[#2]: https://github.com/fwz233-RE/KTR2-Q10-Steam-Linux/issues/2
[#3]: https://github.com/fwz233-RE/KTR2-Q10-Steam-Linux/issues/3
[#4]: https://github.com/fwz233-RE/KTR2-Q10-Steam-Linux/issues/4
[#5]: https://github.com/fwz233-RE/KTR2-Q10-Steam-Linux/issues/5
[#6]: https://github.com/fwz233-RE/KTR2-Q10-Steam-Linux/issues/6
[#7]: https://github.com/fwz233-RE/KTR2-Q10-Steam-Linux/issues/7
[#8]: https://github.com/fwz233-RE/KTR2-Q10-Steam-Linux/issues/8
[#9]: https://github.com/fwz233-RE/KTR2-Q10-Steam-Linux/issues/9
