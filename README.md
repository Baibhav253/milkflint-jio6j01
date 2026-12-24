<div align="center">

# JioRouter AX6000 · MilkFlint

**OpenWrt `25.12.7` firmware configuration for the JioRouter AX6000 (`JIDU6J01`)**

[Latest Release](https://github.com/Baibhav253/milkflint-jio6j01/releases/latest) · [Build Workflow](https://github.com/Baibhav253/milkflint-jio6j01/actions) · [Upstream MilkFlint](https://github.com/OddBlueDog/openwrt)

![OpenWrt 25.12.7](https://img.shields.io/badge/OpenWrt-25.12.7-0f62fe?style=flat-square&labelColor=161b22)
![Target mediatek/filogic](https://img.shields.io/badge/Target-mediatek%2Ffilogic-007d79?style=flat-square&labelColor=161b22)
![SoC MT7986A](https://img.shields.io/badge/SoC-MT7986A-4589ff?style=flat-square&labelColor=161b22)
![Overlay 85 MiB Free](https://img.shields.io/badge/Overlay-~85_MiB_Free-1f883d?style=flat-square&labelColor=161b22)
![License GPL-2.0](https://img.shields.io/badge/License-GPL--2.0-6e7781?style=flat-square&labelColor=161b22)

</div>

---

Unofficial `JIDU6J01` build configuration for [**OddBlueDog/openwrt** (MilkFlint)](https://github.com/OddBlueDog/openwrt) (`milkflint-25.12`, OpenWrt `25.12.7` `r33553-be3d18fc70`). All firmware code, `milkflintd`, `milkflint-dns`, `mt76` patches, `cake_mq`, and web UI belong to **OddBlueDog** and the **OpenWrt** project.

This repository keeps the base image lean (**~85.3 MiB free `/overlay`**, **~329 MB available RAM**) by baking in core services and **LuCI**, while leaving heavier optional packages install-on-demand via `apk`.

---

## Features

| | |
|---|---|
| **1. MilkFlint Web UI & Built-in LuCI**<br>Modern React UI served at `/` backed by the Rust `milkflintd` daemon (35 workers), `Ctrl+K` quick search, light/dark themes, and full **LuCI** (`bootstrap`, `admin-full`, `luci-ssl`) ready under **Open LuCI**. | **2. Wi-Fi 6 (`mt76`) & Diagnostics**<br>Dual-band AX6000 powered by MilkFlint's forked `mt76` driver with 5 GHz stability, block-ack, and DFS fixes. Includes Wi-Fi scan, DFS radar scan, and multi-device **Test bench** (latency under load, jitter, DNS, CPU). |
| **3. `cake_mq` Smart Queue & Steering**<br>`sqm-scripts` and `kmod-sched-cake` pre-installed with the default queue mapped to **`wan`**. Multi-core packet steering (RPS) active out of the box, plus a one-click **Hardware offloading (WED)** toggle in the UI. | **4. AdGuard Home & Encrypted DNS**<br>Pre-installed **AdGuard Home** tuned for `512 MB` RAM (`memlimit 192M`, query log in RAM at `/tmp/adguardhome` capped at `32M`), alongside **`milkflint-dns`** and **`dnsproxy`** for DoH/DoT. |
| **5. Security, Multi-WAN & Accounting**<br>Kernel `nftables` IP blocking via **`banip`**, **`mwan3`** multi-WAN failover/load-balancing, **`miniupnpd-nftables`**, **`nlbwmon`** per-device traffic history, and USB storage support via `block-mount`. | **6. Lean SPI-NAND Footprint**<br>Sized for the `JIDU6J01`'s `256 MB` SPI-NAND: `~85.3 MiB` free `/overlay` on fresh boot. Optional extras (`tailscale`, `openvpn-openssl`, `ddns-scripts`, `usteer`, `samba4-server`, `minidlna`, `mesh11sd`) install cleanly with `apk`. |

---

## Hardware Specifications

| Component | `JIDU6J01` |
|---|---|
| **SoC / CPU** | MediaTek `MT7986A` (quad-core Cortex-A53) |
| **Switch & Ports** | `MT7531` · `1× 1G WAN` (`wan`) + `4× 1G LAN` (`lan1`–`lan4`) |
| **Wireless** | Dual-band Wi-Fi 6 AX6000 (`mt76`) |
| **Memory** | `512 MB` DDR4 (`~329 MB` available on fresh boot) |
| **Flash** | `256 MB` SPI-NAND (`90.0 MiB` `/overlay`, `~85.3 MiB` free) |
| **Expansion / LED** | USB 3.0 · RGB status LED (`red`, `green`, `blue`) |

---

## Flashing

> **Safety:** Use only **`squashfs-sysupgrade.bin`**. Do not touch `BL2`, `FIP`, `u-boot-env`, `Factory`, or `MFG` — leaving those intact keeps factory Wi-Fi calibration and recovery working.

1. Download **`milkflint-jio6j01-1.0.0b11-r33553-be3d18fc70-mediatek-filogic-jiorouter_ax6000-jidu6j01-squashfs-sysupgrade.bin`** from [**Releases**](https://github.com/Baibhav253/milkflint-jio6j01/releases/latest).
2. *(Optional)* Verify SHA-256 on Windows PowerShell:
   ```powershell
   Get-FileHash .\milkflint-jio6j01-*.bin -Algorithm SHA256
   ```
   Expected (`v1.0.0b11-r2`):
   ```text
   457a9c5015b4188f92729fcfa114e916e0a171373e92f931cfd362f8795fb877
   ```
3. Open **System → Backup / Flash Firmware → Flash image** in LuCI and upload the `.bin` file.
4. Untick **Keep settings** when coming from stock OpenWrt or another firmware; leave it ticked when upgrading between builds from this repo.
5. Wait **2–3 minutes** without removing power, then open **`http://192.168.1.1/`** and set an admin password under **System → Admin Password**.

---

## Optional Packages (SSH)

```sh
ssh root@192.168.1.1
```

**Install all optional packages (without Mesh):**
```sh
apk update && apk add --no-cache tailscale openvpn-openssl ddns-scripts ddns-scripts-cloudflare usteer samba4-server minidlna
```

**Install 802.11s Mesh separately (optional):**
```sh
apk update && apk add --no-cache mesh11sd
```

With every optional package **and** Mesh installed on `/overlay`, the router keeps roughly **`~49 MiB` free `/overlay`** and **`~288 MB` available RAM**.

---

## Build Configuration & `JIDU6J01` Changes

| Area | Change |
|---|---|
| **Target** | Switched from `glinet_gl-mt6000` to `jiorouter_ax6000-jidu6j01` (`mt7986a-jiorouter-ax6000-jidu6j01.dts`). |
| **Build Pipeline** | Runs `feeds update -a && feeds install -a` before `make defconfig` so `luci`, `luci-theme-bootstrap`, `luci-mod-admin-full`, and `luci-ssl` are always included; `CONFIG_ALL_KMODS` is disabled. |
| **SQM Default** | [`99-jidu6j01-fixes`](files/etc/uci-defaults/99-jidu6j01-fixes) remaps `sqm.eth1.interface` from `eth1` to `wan` when `eth1` is absent. |
| **APK Repositories** | [`99-jidu6j01-fixes`](files/etc/uci-defaults/99-jidu6j01-fixes) strips unreachable/untrusted `milkflint-packages.pages.dev` entries so `apk update` uses official OpenWrt `25.12.7` feeds cleanly. |
| **AdGuard Home** | Configured with `memlimit '192'` MiB and `querylog_max_mb '32'` MiB in RAM (`/tmp/adguardhome`) to match `512 MB` RAM and reduce SPI-NAND writes. |
| **Upstream Parity** | `milkflint/ui` and `milkflintd` remain unmodified for clean future syncs with `OddBlueDog/openwrt`. |

---

## Credits

- **MilkFlint** (`milkflint-ui`, `milkflintd`, `milkflint-dns`, `mt76`, `cake_mq`): [OddBlueDog/openwrt](https://github.com/OddBlueDog/openwrt) (`milkflint-25.12`)
- **Base System:** [OpenWrt `25.12.7`](https://github.com/openwrt/openwrt)
- **License:** `GPL-2.0-only`
