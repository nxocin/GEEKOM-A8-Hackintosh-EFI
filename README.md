# GEEKOM A8 Hackintosh EFI — macOS Tahoe

OpenCore EFI that boots **macOS Tahoe 26.7.5** on the **GEEKOM A8**
(AMD Ryzen 7 8745HS, Radeon 780M) with GPU acceleration over HDMI.

> ⚠️ Experimental. This relies on the **nullarc** driver and the **AuBox**
> display runtime, which are alpha-quality projects. AMFI boot-args in this
> config relax code-signature validation a lot. Use at your own risk, keep a
> backup EFI on a USB stick, and do not install macOS updates blindly.

## Hardware tested

| Part | Detail |
|---|---|
| Mini PC | GEEKOM A8 |
| CPU | AMD Ryzen 7 8745HS (8C/16T) |
| GPU | Radeon 780M (integrated) |
| RAM | 16 GB DDR5-5600, single SO-DIMM |
| SSD | 1 TB NVMe (stock Wodposit) |
| Wi-Fi/BT | MediaTek MT7922 |
| Ethernet | Realtek RTL8125BG 2.5 GbE |
| Display | HDMI 1920×1080 @ 75 Hz |
| SMBIOS | MacPro7,1 |

## What works

- GPU acceleration (Metal 3) on HDMI, fluid desktop at 1080p75
- Wi-Fi and Bluetooth (MT7922, AirportMtkWlan/AirportMtkBt + BlueToolFixup)
- Ethernet 2.5 GbE (RTL812xLucy), Wake-on-LAN
- Built-in audio in/out (AppleALC + SimpleHDA, `alcid=66`)
- USB rear ports (AuBox xHCI fix), graphical OpenCore picker
- CPU power management / sensors (AMDRyzenCPUPowerManagement)

## Known issues

- **Sleep does not work**: the AuBox display runtime holds a
  `.Display_boot` sleep assertion, so the machine stays awake.
- Newer dynamic wallpapers (Tahoe, Sequoia, Macintosh, Sonoma) render
  white; Ventura-and-older dynamic wallpapers and static photos are fine.
- Dock magnification can lag slightly.
- Bluetooth daemon crashed once after hours of uptime; a reboot fixed it.
- USB-C DisplayPort output untested.
- Full USB port mapping not done.

## BIOS settings

- UMA Frame Buffer Size: **8G**
- Re-Size BAR Support: **Enabled**
- Above 4G Decoding: **Enabled**
- XHCI Hand-off: **Enabled**
- Secure Boot: **Disabled**
- Fast Boot: **Disabled**
- LAN: **Enabled**
- Quiet Boot: your choice (Enabled = GEEKOM logo, Disabled = AMI POST screen)

## Before you boot: generate your own SMBIOS

The serials in `EFI/OC/config.plist` are placeholders
(`CHANGE-ME-SERIAL`, `CHANGE-ME-MLB-0000`, zero UUID/ROM). **Do not use
someone else's serials.** Generate your own MacPro7,1 values with
[GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) or ProperTree and fill in
`PlatformInfo → Generic`: `SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`.

## Install sketch

1. Create a macOS Tahoe installer/recovery USB (e.g. with `macrecovery`).
2. Copy this `EFI` folder to the USB's EFI partition.
3. Set the BIOS options above, boot the USB (F7 boot menu), install.
4. Copy the EFI to the internal SSD's EFI partition.
5. Generate your SMBIOS values before signing in to iCloud.

## Credits

- [OpenCore](https://github.com/acidanthera/OpenCorePkg) and Acidanthera
  kexts (Lilu, VirtualSMC, AppleALC, RestrictEvents, BlueToolFixup…)
- **nullarc** — Radeon 780M acceleration on Tahoe
- **AuBox** — display runtime and xHCI fix (PhxBringup, PhxXhciKick,
  WujieXhciIntx)
- AirportMtkWlan/AirportMtkBt, SimpleHDA, RTL812xLucy,
  AMDRyzenCPUPowerManagement, AMFIPass

All kexts and drivers belong to their respective authors; this repo only
collects a working combination and configuration for this machine.
