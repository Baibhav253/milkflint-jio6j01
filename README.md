<div align="center">

# JioRouter AX6000 · MilkFlint

**Custom OpenWrt `25.12.7` firmware built for the JioRouter AX6000 (`JIDU6J01`)**

[Latest Release](https://github.com/Baibhav253/milkflint-jio6j01/releases/latest) · [GitHub Actions](https://github.com/Baibhav253/milkflint-jio6j01/actions) · [Upstream MilkFlint](https://github.com/OddBlueDog/openwrt)

![OpenWrt 25.12.7](https://img.shields.io/badge/OpenWrt-25.12.7-0f62fe?style=flat-square&labelColor=161b22)
![Target mediatek/filogic](https://img.shields.io/badge/Target-mediatek%2Ffilogic-007d79?style=flat-square&labelColor=161b22)
![SoC MT7986A](https://img.shields.io/badge/SoC-MT7986A-4589ff?style=flat-square&labelColor=161b22)
![Overlay 85 MiB Free](https://img.shields.io/badge/Overlay-~85_MiB_Free-1f883d?style=flat-square&labelColor=161b22)
![License GPL-2.0](https://img.shields.io/badge/License-GPL--2.0-6e7781?style=flat-square&labelColor=161b22)

</div>

---

This repository is an unofficial **`JIDU6J01`** build wrapper for [**OddBlueDog/openwrt** (MilkFlint)](https://github.com/OddBlueDog/openwrt) (`milkflint-25.12`). All MilkFlint UI, `milkflintd`, `milkflint-dns`, `mt76`, and `cake_mq` work belongs to **OddBlueDog** and the **OpenWrt** contributors — this repo only holds the `JIDU6J01` build config, first-boot fixes, and GitHub Actions workflow.

Instead of bloating the base image, heavy optional services are left install-on-demand so you get a fast, clean router with **~85 MiB of free `/overlay`** and **~329 MB of available RAM** on first boot.

---

## Included vs. Optional

| Built into the Firmware | Optional (`apk add`) |
|---|---|
| MilkFlint React UI + `milkflintd` (Rust) | **Tailscale** (`tailscale`) |
| **LuCI** (`bootstrap`, `admin-full`, `luci-ssl`) | **OpenVPN** (`openvpn-openssl`) |
| Forked `mt76` Wi-Fi 6 driver + RPS steering | **DDNS** (`ddns-scripts`, `ddns-scripts-cloudflare`) |
| **`cake_mq` SQM** (default interface set to `wan`) | **Wi-Fi Roaming** (`usteer`) |
| **AdGuard Home** (`memlimit 192M`, RAM query log `32M`) | **Samba4 File Sharing** (`samba4-server`) |
| **Multi-WAN** (`mwan3`), **WireGuard**, **`nlbwmon`** | **MiniDLNA** (`minidlna`) |
| **`banip`**, **`dnsproxy`**, **`miniupnpd-nftables`**, `block-mount` | **802.11s Mesh** (`mesh11sd`) |

---

## Hardware Summary

| | **JioRouter AX6000 (`JIDU6J01`)** |
|---|---|
| **Chipset** | MediaTek `MT7986A` (quad-core Cortex-A53) |
| **Switch & Ports** | `MT7531` · `1× 1G WAN` (`wan`) + `4× 1G LAN` (`lan1`–`lan4`) |
| **Wireless** | Dual-band Wi-Fi 6 AX6000 (`mt76`) |
| **Memory** | `512 MB` DDR4 (`~329 MB` free at boot) |
| **Storage** | `256 MB` SPI-NAND (`90.0 MiB` `/overlay`, `~85.3 MiB` free) |
| **USB / LEDs** | USB 3.0 · RGB status LED (`red`, `green`, `blue`) |

---

## Flashing Guide

> [!IMPORTANT]
> Always flash **`squashfs-sysupgrade.bin` only**. Never flash bootloader (`BL2`/`FIP`), `u-boot-env`, `Factory`, or `MFG` partitions — keeping those untouched preserves your router's factory Wi-Fi calibration and recovery path.

1. Download **`milkflint-jio6j01-1.0.0b11-r33553-be3d18fc70-mediatek-filogic-jiorouter_ax6000-jidu6j01-squashfs-sysupgrade.bin`** from [**Releases**](https://github.com/Baibhav253/milkflint-jio6j01/releases/latest).
2. *(Recommended)* Verify its SHA-256 on Windows:
   ```powershell
   Get-FileHash .\milkflint-jio6j01-*.bin -Algorithm SHA256
   ```
   Expected (`v1.0.0b11-r2`):
   ```text
   457a9c5015b4188f92729fcfa114e916e0a171373e92f931cfd362f8795fb877
   ```
3. In LuCI, go to **System → Backup / Flash Firmware → Flash image**.
4. Upload the `.bin` file:
   - **Switching from stock OpenWrt / another firmware:** untick **Keep settings**.
   - **Upgrading from an older build of this repo:** leave **Keep settings** ticked.
5. Wait **2–3 minutes** without turning off power, then open **`http://192.168.1.1/`** and set a password under **System → Admin Password**.

---

## Post-Install Packages (SSH)

Log in first:
```sh
ssh root@192.168.1.1
```

**Install all optional packages (without Mesh):**
```sh
apk update && apk add --no-cache tailscale openvpn-openssl ddns-scripts ddns-scripts-cloudflare usteer samba4-server minidlna
```

**Install Mesh separately (only if you need 802.11s Mesh):**
```sh
apk update && apk add --no-cache mesh11sd
```

> [!NOTE]
> Even after installing every optional package above **plus** Mesh, the router still keeps roughly **~49 MiB free `/overlay`** and **~288 MB available RAM**.

---

## What We Adjusted for `JIDU6J01`

- Switched target from `glinet_gl-mt6000` to `jiorouter_ax6000-jidu6j01` and disabled `CONFIG_ALL_KMODS` to keep CI builds reasonable.
- Installed feeds before `make defconfig` so **LuCI** (`luci`, `luci-theme-bootstrap`, `luci-mod-admin-full`, `luci-ssl`) is always built in.
- Added [`99-jidu6j01-fixes`](files/etc/uci-defaults/99-jidu6j01-fixes) to:
  - Remap `sqm.eth1.interface` from `eth1` → **`wan`**.
  - Remove broken `milkflint-packages.pages.dev` `apk` repo entries so `apk update` runs cleanly against official OpenWrt `25.12.7` feeds.
- Tuned AdGuard Home for `512 MB` RAM / SPI-NAND (`memlimit '192'`, `querylog_max_mb '32'` in RAM `/tmp/adguardhome`).
- Kept `milkflint/ui` and `milkflintd` untouched so future upstream updates remain straightforward.

---

## Credits

- Upstream **MilkFlint** firmware, UI, and daemon: [OddBlueDog/openwrt](https://github.com/OddBlueDog/openwrt) (`milkflint-25.12`)
- Base OS: [OpenWrt `25.12.7`](https://github.com/openwrt/openwrt)
- License: **GPL-2.0-only**
