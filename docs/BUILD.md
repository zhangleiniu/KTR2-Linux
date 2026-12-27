# Building

**The full image cannot be built from this repository yet.** The scripts come
from upstream's own machine and need changes and files that are not included.
None of the scripts in `tools/` have been run in this fork.

## What is missing

- `sync_and_repack_q10.sh`, `repack_q10_6g128_sparse.py` and
  `verify_q10_6g128_package.py` use the fixed path `/mnt/d/Bin-Download/KTR2`.
- The packaging scripts expect `rootfs/`, and `compile-bootstrap.sh` expects
  `bootstrap/`. Here these are `rootfs-overlay/` and `src/bootstrap/`.
- The verifier imports `inspect_boot_chain`, which is not in the repository.
- Compiled daemons, gamescope, kernel modules, amplifier firmware and the Steam
  seed are not included. They can be extracted from the release images.
- There is no script for compiling the daemons in `src/bootstrap/ktr2_*.c`.

## Changing an existing image

For changes to scripts and configuration, start from the release images on
Ubuntu or WSL2:

```bash
sudo apt-get install gcc-aarch64-linux-gnu qemu-user-static \
    android-sdk-libsparse-utils e2fsprogs python3
simg2img userdata_q10_6g128_linux_20261206.simg rootfs.ext4
```

Mount `rootfs.ext4`, copy the files from `rootfs-overlay/`, and convert it back.
Keep the image at 16 GiB. `sync_and_repack_q10.sh` lists the expected owners and
modes; scripts must be `0755`, which the repository does not record. It also
creates the `/etc/localtime` and `/etc/timezone` links that `ktr2-timezone` needs.

## Components

| Component | Source | Script |
|---|---|---|
| Initramfs `init` | `src/bootstrap/init.c`, static ARM64 | `tools/compile-bootstrap.sh`, with tests under QEMU |
| gamescope | [OpenGamingCollective/gamescope](https://github.com/OpenGamingCollective/gamescope) `3.17.0-ogc1` (`4246b87f49d6116d5f863131dcc401fc52840644`) with `patches/gamescope-kbase-compat-v6.patch` | `tools/build_gamescope_noble_deps.sh`, then `tools/build_gamescope_noble_arm64.sh`, in an ARM64 Ubuntu 24.04 container |
| PanVK on kbase | [panvk-kbase-android](https://github.com/zenithblue-oss/panvk-kbase-android) `cf70e02`; Mesa commit in `patches/panvk-kbase-sources.lock` | None |
| Windows flasher | `src/flasher/ktr2_oneclick_flash.c`, needs `mingw-w64` | `tools/build_flasher.sh` |
