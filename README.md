# Repository for Rockchip Debian Trixie SDK

Debian 13 (trixie) rootfs SDK for Rockchip SoC boards
  - wiki <http://opensource.rock-chips.com/wiki_Main_Page>.

## Quick Start

1. Get the code using the Manifest and Repo tool:
   ```bash
   repo init -u https://github.com/JeffyCN/rockchip-manifests.git -b debian-trixie
   repo sync
   ```
2. Fetch SHA256-locked custom package assets and build with `mkosi`:
   ```bash
   cd debian
   ./scripts/rockchip-fetch-external.sh
   mkdir -p mkosi.packages
   find packages/arm64 -name '*.deb' -exec ln -sf "$(pwd)"/{} mkosi.packages/ \;
   mkosi --profile=rk3588 --package-directory=mkosi.packages
   ```
3. Pack the ext4 partition image:
   ```bash
   mke2fs -t ext4 -L rootfs -d output/rockchip-debian-trixie rockchip-rootfs.img 2G
   ```
4. Flash `rockchip-rootfs.img` to the `rootfs` partition:
   ```bash
   sudo upgrade_tool DI -rootfs rockchip-rootfs.img
   sudo upgrade_tool RD
   ```
5. Boot your device (default login: `root` / `rockchip`, hostname
   `rockchip`, SSH port `22`). See `debian/README.rockchip` for full
   details and the legacy `mk-*.sh` build flow.

## Maintainers

* Jeffy Chen `<jeffy.chen@rock-chips.com>`
