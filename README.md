# OpenWrt for ipTIME BE5100M

**English** | [한국어](README.ko.md)

> [!TIP]
> **Choosing a router for OpenWrt?** Pick one with official OpenWrt support instead, for example an ipTIME model on MediaTek Filogic (such as the AX3000 series). This port is for people who already own a BE5100M.

An unofficial OpenWrt port for the ipTIME BE5100M (Airoha AN7563PT, 512 MiB RAM, 128 MiB SPI-NAND, MT7992 Wi-Fi, EN8811H 2.5G WAN). It keeps the stock U-Boot and never touches the bootloader.

> [!WARNING]
> This is unofficial firmware. Installing it may void your warranty, and if a flash goes wrong you may need a UART connection to recover. Use it at your own risk.

## Status

| Feature | Status |
|---|---|
| 4 LAN ports, WAN (DHCP) | Working |
| 2.5G WAN (EN8811H) | Working |
| Wi-Fi 2.4 / 5 GHz | Working (KR regulatory domain) |
| NPU Wi-Fi acceleration (AN7552) | Working, on by default |
| Hardware routing offload (PPE) | Working, on by default |
| LEDs (CPU, 2.4G, 5G, WAN, LAN), reset and WPS buttons | Working |
| Stock MAC addresses | Working |
| USB 3.0 storage (exFAT, vfat, ext4, ntfs3) | Working |
| LuCI, sysupgrade (keeping settings) | Working |
| USB 2.0 devices, long-term stability | **Untested** |
| Critical temperature trip | None defined (no datasheet) |

Tested on a single unit running stock firmware 16.006 only.

### Throughput (NPU on, hardware offload on, 2.5G WAN, TCP)

| Test | Result |
|---|---|
| Wi-Fi 5 GHz 160 MHz download (r151) | about 1.78 Gbit/s |
| Wi-Fi 5 GHz 160 MHz upload (r151) | about 1.0–1.3 Gbit/s |
| Wired NAT download, PC on a 1 Gbit/s link (r177) | about 950 Mbit/s (link limit) |
| Wired upload, UDP 20 Mbit/s and TCP 200 Mbit/s, 60 s (r151) | no stall |

## Downloads

Get the files from [Releases](../../releases).

| File | Use |
|---|---|
| `…-squashfs-factory_16_006.bin` | install from the stock web UI |
| `…-squashfs-sysupgrade.bin` | upgrade from OpenWrt (keep settings) |
| `…-squashfs-slot.bin` | U-Boot TFTP install (UART) |

## Installing (no UART, via the stock web UI)

1. Open the stock admin page (`192.168.0.1`) → 관리도구 (Management) → 시스템 관리 (System) → 펌웨어 업그레이드 (Firmware upgrade).
2. Upload `openwrt-airoha-an7563-iptime_be5100m-squashfs-factory_16_006.bin`. The file name must contain `_16_006`.
3. Do not power off; the router reboots by itself. Check whether LuCI comes up at `http://192.168.1.1` (user `root`, no password).
   - If LuCI comes up, set a root password.
   - **If OpenWrt (LuCI) does not come up within 5 minutes and the stock firmware returns** (the router reboots once by itself in between), the stock firmware was running from the second slot. Upload the official stock firmware (from the [ipTIME download page](https://iptime.com/support/downloads?dfsid=21&dftid=903)) through the web UI, which brings it back to the main slot, then repeat steps 1–3.

## Installing or recovering with UART (advanced)

Use this if the web install is not possible or OpenWrt no longer boots. You need a 3.3 V USB-UART adapter (connect GND, TX and RX only; never VCC; the UART pin header is populated and labeled on the board), a TFTP server on a PC at `192.168.0.100`, and the `*-slot.bin` image.

1. Connect the UART (115200 8N1), power on and press any key at `Hit any key to stop autoboot` to get the U-Boot `ECNT>` prompt (the countdown is short).
2. Set the PC to a static IP `192.168.0.100/24`, connect it to a LAN port (e.g. LAN1) and start the TFTP server (on Windows, allow TFTP in the firewall). Then run (replace `<len>` with the file size rounded up to a multiple of `0x20000`):

```
tftpboot 0x88000000 openwrt-airoha-an7563-iptime_be5100m-squashfs-slot.bin
crc32 0x88000000 <len>
flash erase 0x2D00000 <len>
flash write 0x2D00000 <len> 0x88000000
flash read 0x2D00000 <len> 0x89000000
crc32 0x89000000 <len>
flash erase <0x2D00000+len> <0x2800000-len>
bootflag read
reset
```

3. Both `crc32` values must match the CRC of the file. If `bootflag read` shows `0`, run `bootflag swap` before `reset` so the second slot (OpenWrt) boots.

> [!CAUTION]
> Write only to `0x2D00000`–`0x54FFFFF` (the second slot). Do not run `saveenv` and do not write to any other address. To boot the stock firmware again from U-Boot, run `bootflag swap` so that the flag is `0`.

## Upgrading

From inside OpenWrt, use LuCI → System → Backup / Flash Firmware and upload a `sysupgrade.bin` (keeping settings is fine). Do not use `-F` (force).

## Returning to stock (no UART, r132 or later)

Run the following in OpenWrt; U-Boot then switches to the stock firmware on the next boot. The stock firmware must still be in the main slot (the normal installed state). Back up your settings first.

```
fw_setenv boot_try 0 && reboot
```

## Known limitations

- The stock reset-button TFTP recovery mode has not been tested. ipTIME Firmware Wizard does not support BE models.
- Releases before r177 sometimes did not come back from a warm reboot. When you upgrade from such a release, the reboot that installs the new image still runs the old one: if the router has not come back within two minutes, power cycle it once; the new image is already written.
- Heavy forwarding through the CPU (routing offload off, or a VPN on the router) can jam the Ethernet frame engine, as on the Xiaomi BE5000 this build is based on. The driver detects it within about 3 s and resets the frame engine in about 0.1 s; TCP connections survive. If the receive DMA itself is stuck, the driver reboots the router (`echo 0 > /sys/module/airoha_eth/parameters/reboot_on_wedge` turns that off). Routing offload is on by default, so this path carries little traffic; the jam itself has not been reproduced on this router.
- Only the official `base`, `luci`, `packages`, `routing`, `telephony` and `video` package feeds are kept. Kernel modules that are not in the image cannot be installed with `apk add kmod-…`.

## Source and building

The source is in junkim0215/openwrt. Each release is built from a tag
(`be5100m-rNNN`); each release note lists its tag and commit.

```
git clone https://github.com/junkim0215/openwrt.git && cd openwrt
git checkout be5100m-rNNN    # e.g. be5100m-r177
./scripts/feeds update -a && ./scripts/feeds install -a
cp <diffconfig> .config && make defconfig && make -j$(nproc)
```

## Other ipTIME devices

- [ipTIME BE3600plus](https://github.com/junkim0215/iptime-be3600plus-openwrt) (Airoha AN7563)
- [ipTIME BE5100plus](https://github.com/junkim0215/iptime-be5100plus-openwrt) (MediaTek MT7987, preview until official OpenWrt support)

## Credits

This port builds on the work of:

- **Ray Liu (xinyooo)**: AN7563 base support (pin controller, NAND bad-block
  tables, U-Boot) and the Xiaomi BE5000, openwrt/openwrt#23960
- **Iscle**: AN7563 Ethernet, switch, PCIe and PPE forwarding, and the
  source-built AN7552 NPU firmware for Wi-Fi offload
- **Pavel Bragin (pabragin)**: the Xiaomi BE5000 build this port is based on
- **Paulo José Rolim Braga Filho (paulojjj)**: the QDMA reset fix
  (openwrt/openwrt#26755), the warm reboot hang fix and the frame-engine
  stall monitor fix (pabragin/xiaomi-be5000-openwrt#13, #15)
- The OpenWrt project

This port was written with the help of Claude (Anthropic), and the changes were tested on real hardware.

Licensed under GPL-2.0.

The image also contains binary firmware for Wi-Fi and the NPU. See the license information of the corresponding OpenWrt packages.
