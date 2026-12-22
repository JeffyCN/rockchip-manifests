# Repository for Rockchip Buildroot 2026.11 SDK

Buildroot 2026.11 rootfs SDK for Rockchip SoC boards
  - wiki <http://opensource.rock-chips.com/wiki_Main_Page>.

## Quick Start

1. Get the code using the Manifest and Repo tool:
   ```bash
   repo init -u https://github.com/JeffyCN/rockchip-manifests.git -b buildroot-2026.11
   repo sync
   ```
2. Configure the target SoC (e.g. RK3588):
   ```bash
   cd buildroot
   ./scripts/rockchip-fetch-external.sh
   make rockchip_rk3588_defconfig
   ```
3. Build the rootfs image:
   ```bash
   make -j$(nproc)
   ```
4. Flash `output/rockchip_rk3588/images/rootfs.ext4` to the `rootfs` partition:
   ```bash
   sudo upgrade_tool DI -rootfs output/rockchip_rk3588/images/rootfs.ext4
   sudo upgrade_tool RD
   ```
5. Boot your device (default login: `root` / `rockchip`, SSH port `22`).
   See `buildroot/README.rockchip` for full details and SoC defconfigs.

## Maintainers

* Jeffy Chen `<jeffy.chen@rock-chips.com>`
