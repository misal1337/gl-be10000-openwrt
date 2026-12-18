# NeoPhoenix for the Slate 7 Pro

> **Slate 7 Pro (GL-BE10000)** firmware. Have a **Beryl 7 (GL-MT3600BE)** or **Beryl AX (GL-MT3000)**? Use [NeoPhoenix for the Beryl 7](https://github.com/misal1337/gl-mt3600be-openwrt) or [for the Beryl AX](https://github.com/misal1337/gl-mt3000-openwrt) instead: the images are not interchangeable.

> [!WARNING]
> **New and not yet tried on a real Slate 7 Pro.** Test builds are published as pre-releases for people who want to try them and can recover the router with GL.iNet's recovery page ([docs/recovery.md](docs/recovery.md)). Please report what works and what does not in [Issues](../../issues).

Open-source firmware for the **GL.iNet Slate 7 Pro (GL-BE10000)** travel router: OpenWrt with a clean, familiar web interface. No GL.iNet software and no cloud services: the router contacts only what you turn on. Free, with updates from this page's releases.

The Slate 7 Pro has the Beryl 7's processor and ports, so it runs the same NeoPhoenix: every feature listed in the [Beryl 7 repository](https://github.com/misal1337/gl-mt3600be-openwrt#features), with screenshots there.

## On the Slate 7 Pro

- **Tri-band Wi-Fi 7** (MediaTek MT7995): 2.4 GHz (2×2), 5 GHz (3×3) and 6 GHz (3×3, up to 320 MHz), with OpenWrt's newest MediaTek driver
- After installing, the Wi-Fi networks are **"Slate 2.4G"**, **"Slate 5.0G"** and **"Slate 6G"**, without a password (6 GHz uses Enhanced Open, which is encrypted). Set a password after logging in.
- **2.5G WAN and 2.5G LAN**, the **USB-C 3.0 port** for 4G/5G modems, phone tethering, USB Ethernet adapters and drives
- The fan is controlled by the router's temperature
- **The touchscreen** shows the screens of [blogic's glinet-panel-ui](https://github.com/blogic/glinet-panel-ui) (traffic, Wi-Fi, clients and more). OpenWrt 25.12 has no driver for this panel and its touch controller, so NeoPhoenix drives them itself. **Not yet tried on a real Slate 7 Pro**: if the screen stays dark or touch is wrong, please open an issue with the output of `logread | grep neophoenix-panel`. To turn it off: `/etc/init.d/neophoenix-panel disable; /etc/init.d/neophoenix-panel stop`.

### Not yet
- NeoPhoenix's own screens (ISP logos, VPN status) on the touchscreen.
- Wi-Fi 7 Multi-Link Operation (MLO) is not set up by the web interface.

## Install

1. Download `slate7pro-neophoenix-sysupgrade.bin` from [Releases](../../releases) and check its SHA-256.
2. Note the Wi-Fi signal and speed you get with GL.iNet's firmware at one or two places, to compare.
3. Install it with GL.iNet's recovery page, or from GL.iNet's web interface with **Keep Settings** off: [docs/recovery.md](docs/recovery.md).
4. Open **https://192.168.8.1** and set a password.

Later updates install from the dashboard (pre-releases are never offered there; the next normal release is).

## How this repository works

NeoPhoenix has one source, in the [Beryl 7 repository](https://github.com/misal1337/gl-mt3600be-openwrt). This repository builds the Slate 7 Pro image from it (the branch or tag in `SOURCE`) and holds the Slate 7 Pro releases, so all routers get the same features and the same version numbers. The Slate 7 Pro's dashboard updater looks for its updates here.

OpenWrt 25.12 does not support the Slate 7 Pro yet (OpenWrt's development version does). The build adds the router's description from OpenWrt's development version to the 25.12 build tools.

## Credits

The web interface is based on Cortex from [g2425g-openwrt](https://github.com/dtechterminal/g2425g-openwrt) (GPL-2.0). Built on [OpenWrt](https://openwrt.org); the Slate 7 Pro's device tree is OpenWrt's. Licensed under GPL-2.0. "Slate" is a GL.iNet product name, used only to identify the hardware; not affiliated with GL.iNet, Tailscale, Amnezia or any ISP. Logo: [Phoenix logo concept](https://www.magnific.com/free-vector/phoenix-logo-concept_7335796.htm), designed by Freepik.
