<h1 align="center">MilkFlint-Jio6J01</h1>

<p align="center">
  <strong>MilkFlint on OpenWrt <code>25.12.7</code> for JioRouter AX6000 (<code>JIDU6J01</code>)</strong><br>
  <code>MT7986A</code> · <strong>kernel 6.12</strong> · Wi-Fi 6 · 512 MB RAM · 256 MB SPI-NAND · ~85 MB Free Overlay
</p>

<p align="center">
  <a href="https://github.com/Baibhav253/milkflint-jio6j01/releases"><img src="https://img.shields.io/badge/release-v1.0.0b11--r2-ff6188?style=flat-square&labelColor=2d2a2e" alt="Release v1.0.0b11-r2"></a>
  <a href="https://github.com/OddBlueDog/openwrt"><img src="https://img.shields.io/badge/base-OpenWrt_25.12.7-fc9867?style=flat-square&labelColor=2d2a2e" alt="OpenWrt 25.12.7"></a>
  <img src="https://img.shields.io/badge/target-mediatek%2Ffilogic-78dce8?style=flat-square&labelColor=2d2a2e" alt="mediatek/filogic">
  <img src="https://img.shields.io/badge/kernel-6.12.122-a9dc76?style=flat-square&labelColor=2d2a2e" alt="Kernel 6.12.122">
  <img src="https://img.shields.io/badge/free_overlay-~85_MiB-ab9df2?style=flat-square&labelColor=2d2a2e" alt="~85 MiB Free Overlay">
  <img src="https://img.shields.io/badge/LuCI-built_in-ffd866?style=flat-square&labelColor=2d2a2e" alt="LuCI Built In">
</p>

---

**MilkFlint-Jio6J01** brings [OddBlueDog's MilkFlint](https://github.com/OddBlueDog/openwrt) (`milkflint-25.12`) firmware to the **JioRouter AX6000 (`JIDU6J01`)** — pairing the forked `mt76` Wi-Fi 6 driver, `cake_mq` Smart Queue, and MilkFlint's modern React + Rust (`milkflintd`) web UI with **LuCI built in** and **~85 MiB free `/overlay`**.

- **Pure `JIDU6J01` focus:** Built directly from OpenWrt `25.12.7`'s `mt7986a-jiorouter-ax6000-jidu6j01.dts` — zero changes to bootloader, `Factory` Wi-Fi calibration, or `MFG`.
- **Lean & SPI-NAND friendly:** Heavy optional packages stay install-on-demand so fresh installs keep **~85 MiB free `/overlay`**, and AdGuard Home's query log runs in **RAM (`/tmp/adguardhome`, capped at 32 MiB)** with `memlimit 192 MiB`.
- **Ready out of the box:** **Open LuCI** works immediately (`luci-theme-bootstrap`, `luci-mod-admin-full`, `luci-ssl`), SQM defaults to **`wan`** (instead of Flint 2's `eth1`), and broken upstream `milkflint-packages.pages.dev` `apk` repos are stripped so `apk update` runs cleanly.

> [!TIP]
> **Coming from stock OpenWrt, Cortex, or another firmware?** **Uncheck "Keep settings"** (or run `sysupgrade -n`).
> **Upgrading from an earlier MilkFlint-Jio6J01 build?** You can leave **Keep settings** checked.

---

## Features Built Into the Image

| Category | Included |
|---|---|
| **Web UI & Core** | MilkFlint UI (`milkflint-ui`), Rust backend (`milkflintd`), **LuCI** (`luci`, `luci-theme-bootstrap`, `luci-mod-admin-full`, `luci-ssl`), **Test bench** |
| **Wi-Fi & Performance** | Forked `mt76` 5 GHz stability fixes, **`cake_mq`** SQM (`sqm-scripts` + `kmod-sched-cake`, defaulted to `wan`), multi-core packet steering (RPS), hardware offload (WED) toggle |
| **DNS & Security** | **AdGuard Home** (tuned for 512 MB RAM), **`milkflint-dns`**, **`dnsproxy`**, **`banip`**, **`miniupnpd-nftables`** |
| **Networking & Monitoring** | **Multi-WAN (`mwan3`)**, **WireGuard** (`wireguard-tools`), **`nlbwmon`** bandwidth stats, **USB storage** (`block-mount`) |

---

## Hardware Specs (`JIDU6J01`)

| Spec | Value |
|---|---|
| **SoC / CPU** | MediaTek **MT7986A** (quad-core Cortex-A53) |
| **Wi-Fi** | AX6000 Dual-Band Wi-Fi 6 (`mt76` driver) |
| **RAM** | **512 MB** DDR4 (`~329 MB` free on fresh boot) |
| **Flash** | **256 MB** SPI-NAND (`90.0 MiB` `/overlay`, **`~85.3 MiB` free**) |
| **Ports** | `1× 1G WAN` (`wan`) + `4× 1G LAN` (`lan1`–`lan4`) |
| **Switch** | MediaTek **MT7531** |
| **USB** | USB 3.0 |
| **LEDs** | RGB (`red:status`, `green:status`, `blue:status`) |

---

## Download & Safe Flashing

> [!WARNING]
> **Only ever flash `squashfs-sysupgrade.bin`.** Never flash `BL2`, `FIP`, `u-boot-env`, `Factory` (Wi-Fi calibration), or `MFG`.

1. Download **`milkflint-jio6j01-1.0.0b11-r33553-be3d18fc70-mediatek-filogic-jiorouter_ax6000-jidu6j01-squashfs-sysupgrade.bin`** (and `SHA256SUMS`) from the [**Releases page**](https://github.com/Baibhav253/milkflint-jio6j01/releases/latest).
2. *(Optional)* Verify checksum on Windows PowerShell:
   ```powershell
   Get-FileHash .\milkflint-jio6j01-*.bin -Algorithm SHA256
   ```
   Expected (`v1.0.0b11-r2`):
   ```text
   457a9c5015b4188f92729fcfa114e916e0a171373e92f931cfd362f8795fb877
   ```
3. Open LuCI → **System → Backup / Flash Firmware → Flash image**.
4. Upload the `.bin` file, **untick "Keep settings"**, and click **Continue**.
5. Wait **2–3 minutes** without unplugging power, then connect and open **`http://192.168.1.1/`** (blank password on fresh install — set one under **System → Admin Password**).

---

## Post-Install Commands (SSH)

Connect via SSH after flashing:
```sh
ssh root@192.168.1.1
```

### 1. Install All Optional Packages (No Mesh)
Installs **Tailscale**, **OpenVPN**, **DDNS (Cloudflare)**, **Wi-Fi Roaming (`usteer`)**, **Samba4 file sharing**, and **MiniDLNA** in one line:
```sh
apk update && apk add --no-cache tailscale openvpn-openssl ddns-scripts ddns-scripts-cloudflare usteer samba4-server minidlna
```

### 2. Install Mesh Separately (Optional)
Only run this if you actually use **802.11s Mesh**:
```sh
apk update && apk add --no-cache mesh11sd
```

> [!NOTE]
> After installing **all** optional packages + Mesh on `/overlay`, your `JIDU6J01` still keeps roughly **`~49 MiB` free `/overlay`** and **`~288 MB` available RAM**.

---

## What's Different From Upstream MilkFlint (`GL-MT6000`)?

- **Target:** `jiorouter_ax6000-jidu6j01` (`mt7986a-jiorouter-ax6000-jidu6j01.dts`), `CONFIG_ALL_KMODS` disabled for faster CI builds.
- **LuCI baked in:** `luci`, `luci-theme-bootstrap`, `luci-mod-admin-full`, and `luci-ssl` built cleanly after `feeds install -a`.
- **Optional heavy packages:** kept install-on-demand via `apk add` to preserve SPI-NAND `/overlay` space.
- **First-boot fixes** ([`99-jidu6j01-fixes`](files/etc/uci-defaults/99-jidu6j01-fixes)):
  - Remaps `sqm.eth1.interface` from `eth1` → **`wan`**.
  - Removes broken/untrusted `milkflint-packages.pages.dev` entries from `/etc/apk/repositories*`.
- **AdGuard Home RAM limits:** `memlimit '192'` MiB, `querylog_max_mb '32'` MiB (query log stays in RAM `/tmp/adguardhome`).
- **UI & daemon:** `milkflint/ui` and `milkflintd` are kept **100% upstream** for clean future upgrades.

---

## Credits

- **MilkFlint** & `mt76` / `cake_mq` / `milkflintd` / UI: [OddBlueDog/openwrt](https://github.com/OddBlueDog/openwrt) (`milkflint-25.12`)
- **OpenWrt 25.12.7:** [openwrt/openwrt](https://github.com/openwrt/openwrt)
- **JIDU6J01** build config & first-boot fixes: `Baibhav253/milkflint-jio6j01`

Licensed under **GPL-2.0-only** (matching OpenWrt and MilkFlint).
