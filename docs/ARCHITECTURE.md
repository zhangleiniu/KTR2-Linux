# Architecture

Condensed from upstream's documentation. The design is upstream's work, and the
display details below have not been measured independently.

## Boot

1. `boot_a` holds the stock Android GKI 6.1.25 kernel.
2. `init_boot_a` holds a BusyBox initramfs. `init.c` loads the vendor modules and
   looks for a UFS partition named `userdata` of at least 16 GiB.
3. It switches to the 16 GiB read-only ext4 root in that partition.
4. `ktr2-rcS` loads optional modules, mounts the Steam partition, and starts
   D-Bus, networking, audio and the device daemons.
5. `ktr2-kms-handoff` opens the display and passes it to gamescope, which starts
   Steam as an unprivileged user (UID 1000).

The rest of `userdata` is formatted as a separate partition for Steam and saved
settings. Since the root is read-only, changing files live there or in `/run`.

The stock kernel is kept because, according to upstream, mainline Linux has no
usable display, GPU, Wi-Fi or charging drivers for MT6878.

## Graphics

`mali_kbase` exposes `/dev/mali0` but no DRM render node, which the standard
gamescope DRM backend requires. Two pieces work around this:

- **gamescope patch.** Adds `--backend ktr2kms`. PanVK allocates linear DMA-BUFs
  at the panel's native 1080×1620, and gamescope imports them into the MediaTek
  display driver and presents them without a CPU copy. The GPU rotates the image
  to landscape.
- **`ktr2_kms_handoff.c`.** Opens `/dev/dri/card0` as root, sends the descriptor
  to gamescope over a Unix socket, and exits, so the compositor needs no root
  access.

If this path fails repeatedly, the session falls back to gamescope inside Weston.

## Daemons and shims

Sources are in `src/bootstrap/` unless noted.

| Component | Purpose |
|---|---|
| `ktr2_sysvipc.c` | Preloaded library that provides System V IPC, which the kernel lacks |
| `ktr2_inputd.c` | Controller hotkeys, touch rotation and scrolling |
| `ktr2_hotplugd.c` | Device nodes for controllers connected after boot, since the kernel has no devtmpfs |
| `ktr2_steamos_manager.c` | D-Bus service behind Steam's brightness, power and GPU controls |
| `ktr2_mango_hw.c` | Preloaded library that gives MangoHud its hardware readings |
| `ktr2_boostd.c` | CPU and GPU frequency policy |
| `ktr2_powerbuttond.c` | Power button, suspend and resume |
| `ktr2_bt_bridge.c` | Connects the MediaTek Bluetooth driver to the standard Linux Bluetooth stack |
| `ktr2-volumed` (`rootfs-overlay/`) | Volume, and speaker or headphone switching |
| `ktr2-timezone` (`rootfs-overlay/`) | Time zone and Wi-Fi country; added in this fork |

The scripts avoid the `oca72xxx_*` ALSA controls: upstream found that they
outlive their driver and can crash the kernel. The amplifier is controlled
through sysfs instead.
