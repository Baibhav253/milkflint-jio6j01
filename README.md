# MilkFlint for JioRouter AX6000 (`JIDU6J01`)

Builds **MilkFlint** ([OddBlueDog/openwrt](https://github.com/OddBlueDog/openwrt), branch `milkflint-25.12`) as a `sysupgrade.bin` image for the **JioRouter AX6000 (`JIDU6J01`)** (`mediatek/filogic`, MediaTek `MT7986A`).

## Hardware Notes (`JIDU6J01` vs `GL-MT6000`)
- Same **MT7986A** CPU, **mt76** Wi-Fi, and **MT7531** switch (so MilkFlint's 5 GHz `mt76` fixes, Ethernet RSS, and `cake_mq` SQM match the hardware).
- **512 MB RAM / 256 MB SPI-NAND** (`~109 MB` `/overlay`):
  - AdGuard Home `memlimit` is tuned from `384` MiB → **`192` MiB**.
  - AdGuard Home query log stays in **RAM (`/tmp/adguardhome`)**, capped at **`32` MiB** (instead of `64` MiB) to avoid filling RAM and avoid SPI-NAND wear.
  - `CONFIG_ALL_KMODS` is disabled to keep GitHub Actions build times fast.
- **Ports:** `1× 1G WAN` (`wan`) + `4× 1G LAN` (`lan1`–`lan4`).

## Build Output
The **Build Firmware** GitHub Actions workflow outputs:
- `milkflint-*-jiorouter_ax6000-jidu6j01-squashfs-sysupgrade.bin`
- `SHA256SUMS`

## Safe Flashing Instructions
> Only ever flash **`squashfs-sysupgrade.bin`**. Never flash bootloader (`BL2`/`FIP`), `u-boot-env`, `Factory` (Wi-Fi calibration), or `MFG`.

1. Back up your current config and keep a copy of stock OpenWrt `25.12.6` `sysupgrade.bin` on your PC.
2. Open LuCI → **System → Backup / Flash Firmware → Flash image**.
3. Upload **`milkflint-*-jiorouter_ax6000-jidu6j01-squashfs-sysupgrade.bin`**.
4. **Untick "Keep settings"** when switching from stock OpenWrt / Cortex to MilkFlint.
5. Wait for reboot, then open `http://192.168.1.1/` (LuCI remains available under **Advanced**).
