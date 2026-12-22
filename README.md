# Repository for Rockchip OpenWrt 25.12 SDK

OpenWrt 25.12 rootfs SDK for Rockchip SoC boards
  - wiki <http://opensource.rock-chips.com/wiki_Main_Page>.

## Quick Start

1. Get the code using the Manifest and Repo tool:
   ```bash
   repo init -u https://github.com/JeffyCN/rockchip-manifests.git -b openwrt-25.12
   repo sync
   ```
2. Configure the target SoC (e.g. RK3588):
   ```bash
   cd openwrt
   ./scripts/feeds install -a
   make rockchip_rk3588_defconfig
   ```
3. Build the rootfs image:
   ```bash
   make -j$(nproc)
   ```
4. Flash `bin/targets/rockchip/armv8-glibc/openwrt-rockchip-armv8-rockchip_sdk_rootfs-ext4-rootfs.img`
   to the `rootfs` partition:
   ```bash
   sudo upgrade_tool DI -rootfs bin/targets/rockchip/armv8-glibc/openwrt-rockchip-armv8-rockchip_sdk_rootfs-ext4-rootfs.img
   sudo upgrade_tool RD
   ```
5. Boot your device (default login: `root` / `rockchip`, SSH port `22`).
   See `openwrt/README.rockchip` for full details and kernel notes.

## Maintainers

* Jeffy Chen `<jeffy.chen@rock-chips.com>`
