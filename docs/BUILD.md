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

## Adding the fixes to the release image

Not tested as a whole: on the test device, most fixes were installed on the
running system instead. On Ubuntu or WSL2, with about 20 GB free:

```bash
sudo apt-get install android-sdk-libsparse-utils e2fsprogs
simg2img userdata_q10_6g128_linux_20261206.simg rootfs.ext4
sudo mkdir -p /mnt/ktr2
sudo mount -o loop rootfs.ext4 /mnt/ktr2

# Run from the root of this repository.
for f in \
    etc/init.d/ktr2-rcS \
    etc/NetworkManager/dispatcher.d/99-ktr2-wifi-tune \
    usr/bin/steamos-polkit-helpers/jupiter-biosupdate \
    usr/bin/steamos-polkit-helpers/steamos-update \
    usr/bin/steamos-select-branch \
    usr/sbin/ktr2-timezone \
    usr/sbin/ktr2-wifi; do
    sudo install -o 0 -g 0 -m 0755 "rootfs-overlay/$f" "/mnt/ktr2/$f"
done
sudo ln -sfn /run/ktr2/localtime /mnt/ktr2/etc/localtime
sudo ln -sfn /run/ktr2/timezone /mnt/ktr2/etc/timezone

sudo umount /mnt/ktr2
e2fsck -fn rootfs.ext4
img2simg rootfs.ext4 userdata_fixed.simg
```

- Do not copy all of `rootfs-overlay/`. Its `etc/ktr2-local-login` disables the
  USB console login that the release image enables.
- To log in over the USB console, set your own root password hash (SHA-512) in
  `etc/shadow` while the image is mounted.
- Upstream uses `repack_q10_6g128_sparse.py` instead of `img2simg`, with chunks of
  at most 64 MiB for SP Flash Tool. `img2simg` output has not been flashed here.

## Components

| Component | Source | Script |
|---|---|---|
| Initramfs `init` | `src/bootstrap/init.c`, static ARM64, needs `gcc-aarch64-linux-gnu` and `qemu-user-static` | `tools/compile-bootstrap.sh`, with tests under QEMU |
| gamescope | [OpenGamingCollective/gamescope](https://github.com/OpenGamingCollective/gamescope) `3.17.0-ogc1` (`4246b87f49d6116d5f863131dcc401fc52840644`) with `patches/gamescope-kbase-compat-v6.patch` | `tools/build_gamescope_noble_deps.sh`, then `tools/build_gamescope_noble_arm64.sh`, in an ARM64 Ubuntu 24.04 container |
| PanVK on kbase | [panvk-kbase-android](https://github.com/zenithblue-oss/panvk-kbase-android) `cf70e02`; Mesa commit in `patches/panvk-kbase-sources.lock` | None |
| Windows flasher | `src/flasher/ktr2_oneclick_flash.c`, needs `mingw-w64` | `tools/build_flasher.sh` |
