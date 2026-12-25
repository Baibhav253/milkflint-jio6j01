<div align="center">

# JioRouter AX6000 · MilkFlint

**OpenWrt `25.12.7` firmware configuration for the JioRouter AX6000 (`JIDU6J01` & `JIDU6101`)**

[Latest Release](https://github.com/Baibhav253/milkflint-jio6j01/releases/latest) · [Build Workflow](https://github.com/Baibhav253/milkflint-jio6j01/actions) · [Upstream MilkFlint](https://github.com/OddBlueDog/openwrt)

![OpenWrt 25.12.7](https://img.shields.io/badge/OpenWrt-25.12.7-0f62fe?style=flat-square&labelColor=161b22)
![Target mediatek/filogic](https://img.shields.io/badge/Target-mediatek%2Ffilogic-007d79?style=flat-square&labelColor=161b22)
![SoC MT7986A](https://img.shields.io/badge/SoC-MT7986A-4589ff?style=flat-square&labelColor=161b22)
![Overlay 85 MiB Free](https://img.shields.io/badge/Overlay-~85_MiB_Free-1f883d?style=flat-square&labelColor=161b22)
![License GPL-2.0](https://img.shields.io/badge/License-GPL--2.0-6e7781?style=flat-square&labelColor=161b22)

</div>

---

Custom JioRouter AX6000 (`JIDU6J01` & `JIDU6101`) build configuration for [**OddBlueDog/openwrt** (MilkFlint)](https://github.com/OddBlueDog/openwrt) (`milkflint-25.12`, OpenWrt `25.12.7` `r33553-be3d18fc70`). All firmware code, `milkflintd`, `milkflint-dns`, `mt76` patches, `cake_mq`, and web UI belong to **OddBlueDog** and the **OpenWrt** project.

This repository keeps the base image lean (**~85.3 MiB free `/overlay`**, **~329 MB available RAM**) by baking in core services and **LuCI**, while leaving heavier optional packages install-on-demand via `apk`.

---

## Features

| | |
|---|---|
| **1. MilkFlint Web UI & Built-in LuCI**<br>Modern React UI served at `/` backed by the Rust `milkflintd` daemon (35 workers), `Ctrl+K` quick search, light/dark themes, and full **LuCI** (`bootstrap`, `admin-full`, `luci-ssl`) ready under **Open LuCI**. | **2. Wi-Fi 6 (`mt76`) & Diagnostics**<br>Dual-band AX6000 powered by MilkFlint's forked `mt76` driver with 5 GHz stability, block-ack, and DFS fixes. Includes Wi-Fi scan, DFS radar scan, and multi-device **Test bench** (latency under load, jitter, DNS, CPU). |
| **3. `cake_mq` Smart Queue & Steering**<br>`sqm-scripts` and `kmod-sched-cake` pre-installed with the default queue mapped to **`wan`**. Multi-core packet steering (RPS) active out of the box, plus a one-click **Hardware offloading (WED)** toggle in the UI. | **4. AdGuard Home & Encrypted DNS**<br>Pre-installed **AdGuard Home** tuned for `512 MB` RAM (`memlimit 192M`, query log in RAM at `/tmp/adguardhome` capped at `32M`), alongside **`milkflint-dns`** and **`dnsproxy`** for DoH/DoT. |
| **5. Security, Multi-WAN & Accounting**<br>Kernel `nftables` IP blocking via **`banip`**, **`mwan3`** multi-WAN failover/load-balancing, **`miniupnpd-nftables`**, **`nlbwmon`** per-device traffic history, and USB storage support via `block-mount`. | **6. Lean SPI-NAND Footprint**<br>Sized for the JioRouter AX6000's `256 MB` SPI-NAND (`JIDU6J01` & `JIDU6101`): `~85.3 MiB` free `/overlay` on fresh boot. Optional extras (`tailscale`, `openvpn-openssl`, `ddns-scripts`, `usteer`, `samba4-server`, `minidlna`, `mesh11sd`) install cleanly with `apk`. |

---

## Supported Models

| Model | Status |
|---|---|
| `JioRouter AX6000 JIDU6J01` | Supported |
| `JioRouter AX6000 JIDU6201` | Supported |
| `JioRouter AX6000 JIDU6401` | Supported |
| `JioRouter AX6000 JIDU6601` | Supported |
| `JioRouter AX6000 JIDU6701` | Supported |
| `JioRouter AX6000 JIDU6101` | Supported |

---

## Hardware Specifications

| Component | JioRouter AX6000 (`JIDU6J01` / `JIDU6101`) |
|---|---|
| **SoC / CPU** | MediaTek `MT7986A` (quad-core Cortex-A53) |
| **Switch & Ports** | `MT7531` · `1× 1G WAN` (`wan`) + `4× 1G LAN` (`lan1`–`lan4`) |
| **Wireless** | Dual-band Wi-Fi 6 AX6000 (`mt76`) |
| **Memory** | `512 MB` DDR4 (`~329 MB` available on fresh boot) |
| **Flash** | `256 MB` SPI-NAND (`90.0 MiB` `/overlay`, `~85.3 MiB` free) |
| **Expansion / LED** | USB 2.0 · RGB status LED (`red`, `green`, `blue`) |

---

## Installation

### 1. Download & Verify

Download the matching `.bin` for your router model and `SHA256SUMS` from [**Releases**](https://github.com/Baibhav253/milkflint-jio6j01/releases/latest):
- **`JIDU6J01`** *(also 6201 / 6401 / 6601 / 6701)*: `milkflint-jio6j01-1.0.0b12-r33553-be3d18fc70-mediatek-filogic-jiorouter_ax6000-jidu6j01-squashfs-sysupgrade.bin`
- **`JIDU6101`**: `milkflint-jio6j01-1.0.0b12-r33553-be3d18fc70-mediatek-filogic-jiorouter_ax6000-jidu6101-squashfs-sysupgrade.bin`

**Verify SHA-256 (Windows PowerShell):**
```powershell
Get-FileHash .\milkflint-jio6j01-*.bin -Algorithm SHA256
```

**Verify SHA-256 (Linux / macOS):**
```sh
sha256sum -c SHA256SUMS
```

Expected (`milkflint-1.0.0b12`):
```text
9001d06cf7e5a67ad463e8cc752322d73fd369a253bb4ff9a38566653d5610ef  ...jidu6j01-squashfs-sysupgrade.bin
96c52f051c49a333635559567bb40c1d0a4713a63dbcdf4371edeb7d6cc32bdf  ...jidu6101-squashfs-sysupgrade.bin
```

### 2. Flash via Web UI

| Switch | Where to go | Action |
|---|---|---|
| **Official OpenWrt → MilkFlint** | **System → Backup / Flash Firmware → Flash image** | Upload the MilkFlint `.bin` · **uncheck** Keep settings · flash |
| **MilkFlint → Official OpenWrt** | **System → Upgrade → A file of your own** | Upload official OpenWrt `.bin` · **uncheck** Keep settings · flash |

Wait **2–3 minutes** without removing power. Open **`http://192.168.1.1/`** and set an admin password under **System → Admin Password** (blank on fresh install).

### 3. Flash via SSH *(optional)*

**Clean install (replace `<model>` with `jidu6j01` or `jidu6101`):**
```sh
scp -O milkflint-jio6j01-*-jiorouter_ax6000-<model>-squashfs-sysupgrade.bin root@192.168.1.1:/tmp/
ssh root@192.168.1.1
cat /tmp/sysinfo/board_name    # jiorouter,ax6000-jidu6j01 or jiorouter,ax6000-jidu6101
sysupgrade -T /tmp/milkflint-jio6j01-*-jiorouter_ax6000-<model>-squashfs-sysupgrade.bin
sysupgrade -n /tmp/milkflint-jio6j01-*-jiorouter_ax6000-<model>-squashfs-sysupgrade.bin
```

**Upgrade keeping settings (from an older `MilkFlint-Jio6J01` build):**
```sh
sysupgrade /tmp/milkflint-jio6j01-*-jiorouter_ax6000-jidu6j01-squashfs-sysupgrade.bin
```

SSH disconnects during flash — this is normal. Wait **2–3 minutes** for reboot.

### 4. First Boot

1. Connect a cable into any LAN port (**`lan1`–`lan4`**), or join the default open **`MilkFlint`** Wi-Fi network.
2. Open **`http://192.168.1.1/`** — sign in with an **empty password**, then set one under **System → Admin Password**.
3. Open **Wi-Fi** — both `2.4 GHz` and `5 GHz` start enabled with country code **`IN`** (`MilkFlint`), so set your **WPA2/WPA3** password.
4. **Open LuCI** is available anytime from the bottom of the left sidebar.

### 5. Going Back to Official OpenWrt

Download the official OpenWrt `25.12.x` `jiorouter_ax6000-jidu6j01-squashfs-sysupgrade.bin`, upload it via **System → Backup / Flash Firmware → Flash image** (or **System → Upgrade → A file of your own**), and **uncheck Keep settings**.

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

## Credits

- **MilkFlint** (`milkflint-ui`, `milkflintd`, `milkflint-dns`, `mt76`, `cake_mq`): [OddBlueDog/openwrt](https://github.com/OddBlueDog/openwrt) (`milkflint-25.12`)
- **Base System:** [OpenWrt `25.12.7`](https://github.com/openwrt/openwrt)
- **License:** `GPL-2.0-only`
