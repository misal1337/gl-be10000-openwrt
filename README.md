# NeoPhoenix for the Slate 7 Pro

> **Slate 7 Pro (GL-BE10000)** firmware. NeoPhoenix for the other routers: [Beryl 7 (GL-MT3600BE)](https://github.com/misal1337/gl-mt3600be-openwrt), [Beryl AX (GL-MT3000)](https://github.com/misal1337/gl-mt3000-openwrt) and [Flint 2 (GL-MT6000)](https://github.com/misal1337/gl-mt6000-openwrt). The images are not interchangeable.

> [!WARNING]
> **Disclaimer: this firmware has not been tested on a real Slate 7 Pro yet.** It is built and checked automatically, but nobody has started it on the router. Wi-Fi, the touchscreen, the fan or the ports may not work, and the router may not start.
>
> - **You install it at your own risk**, without any warranty. It may affect GL.iNet's warranty.
> - Do not install it on a router you depend on.
> - Before you start, read [how to recover the router](docs/recovery.md) and download GL.iNet's own firmware, so you can go back.
> - Please report what works and what does not in [Issues](../../issues).

**[Download NeoPhoenix 3.9.1 for the Slate 7 Pro](https://github.com/misal1337/gl-be10000-openwrt/releases/download/v3.9.1/slate7pro-neophoenix-sysupgrade.bin)** (28 MB, pre-release)

[Release notes and SHA-256](https://github.com/misal1337/gl-be10000-openwrt/releases/tag/v3.9.1) · [How to install](#install) · [All releases](https://github.com/misal1337/gl-be10000-openwrt/releases)

Open-source firmware for the **GL.iNet Slate 7 Pro (GL-BE10000)** travel router: OpenWrt with a clean, familiar web interface. No GL.iNet software and no cloud services: the router contacts only what you turn on. Free, with updates from this page's releases.

![NeoPhoenix dashboard](https://raw.githubusercontent.com/misal1337/gl-mt3600be-openwrt/main/docs/screenshots/1-dashboard.png)

<sub>The dashboard, shown on a Beryl 7. Public addresses and names are blurred or removed. [More screenshots](https://github.com/misal1337/gl-mt3600be-openwrt#screenshots)</sub>

## On the Slate 7 Pro

The Slate 7 Pro has the Beryl 7's processor and ports, so it runs the same NeoPhoenix, plus:

- **The touchscreen** shows traffic, Wi-Fi with QR codes, clients, interfaces, ports and system pages, from [blogic's glinet-panel-ui](https://github.com/blogic/glinet-panel-ui). OpenWrt 25.12 has no driver for this screen, so NeoPhoenix drives it itself. If it stays dark or touch is wrong, the router still works: please open an issue with the output of `logread | grep neophoenix-panel`. To turn it off: `/etc/init.d/neophoenix-panel disable; /etc/init.d/neophoenix-panel stop`.
- **6 GHz Wi-Fi**. After installing, the networks are **"Slate 2.4G"**, **"Slate 5.0G"** and **"Slate 6G"**, without a password (6 GHz uses Enhanced Open, which is encrypted). Set a password after logging in.
- **2.5G WAN and 2.5G LAN**, and the **USB-C 3.0 port** for 4G/5G modems, phone tethering, USB Ethernet adapters and drives
- The fan follows the router's temperature

### Not yet
- NeoPhoenix's own pages (ISP logos, VPN status) on the touchscreen
- Wi-Fi 7 Multi-Link Operation (MLO) is not set up by the web interface

## Features

### Dashboard
- **Your ISP at a glance**: name and logo for every Internet connection, IPv4 and IPv6 addresses, uptime and the link speed of each port
- **Internet chart** for the last hour, day, week or month: throughput, latency to up to 3 services you pick, packet loss and connections, a line per ISP
- **Internet health bars**: an hourly bar per connection for the last 31 days, green, yellow or red, grey while the router was off
- **Speed test** and latency of each connection, **Wake on LAN** for wired devices (pin the ones you wake often), monthly data usage
- Router picture, NeoPhoenix, OpenWrt and Linux kernel versions, and a retro dot-matrix clock in the top bar
- **Blur IPs** in the user menu: one switch that blurs every IPv4 and IPv6 address and the router's own domain names (Dynamic DNS, certificates) in the web interface, for screenshots and for showing it to others
- **Topology** map, **Clients** with device pictures, **Ports** and **Insights**

### Internet
- **Multi-WAN failover** across the WAN port, the Wi-Fi repeater and USB tethering: order them with WAN Priority, and the dashboard follows
- **Hotel Wi-Fi repeater** with captive-portal login pages, shared with every device; saved networks join automatically
- **Internet over USB**: Android and iPhone tethering, 4G/5G modems and sticks of any maker, with their model, band, signal and USB link speed shown
- **USB Ethernet adapters** (1G to 10G: Realtek, ASIX, Aquantia and more) become extra LAN ports when plugged in
- **Gateway Ports**: each port coloured by its link speed, with its chipset, a speed setting (Auto, or a maximum), and its role: the WAN port can serve the LAN while the Internet comes by the repeater or USB, and gets its WAN settings back afterwards
- **IPv6 Passthrough** on by default, hardware NAT (PPPoE included), Detect MTU, Smart Queues
- **Router Mode**: Access Point or DMZ
- **Zapret Unblocking**: opens sites a provider blocks by name, with no VPN and at full speed

### Wi-Fi
- **Tri-band Wi-Fi 7** (MediaTek MT7995): 2.4 GHz (2×2), 5 GHz (3×3, 160 MHz, DFS channels) and 6 GHz (3×3, up to 320 MHz), with OpenWrt's newest MediaTek driver; Channel AI to pick the clearest channel
- Per-network settings: fast roaming (802.11r/k/v), multicast to unicast, MAC filter, IoT mode and a one-click IoT network on 2.4 GHz
- The Wi-Fi country is set from your Internet location after a reset

### VPN and remote access
- **Tailscale** (official build): login link or auth key, exit node, subnet routes, Network Check with the nearest relays, Taildrop to a USB drive (FAT32, NTFS or ext4; refused without one), updates from the admin console, and a login that can survive a factory reset
- **ZeroTier**: join a network with its ID and choose whether its devices may open the router and your LAN
- **Address clashes** between your LAN and any VPN are shown, and your LAN always stays reachable
- **AmneziaWG**: import from the Amnezia app; shows the country, server and last handshake
- **PIA VPN**, **NordVPN** and **Proton VPN**: pick regions or import the provider's files; **OpenVPN** for everyone else
- **WireGuard** tunnels; **Route All** and **Kill Switch** switches on every VPN, one VPN carrying all traffic at a time
- **Dynamic DNS** (Cloudflare and more) with **SSL certificates** from Let's Encrypt, ZeroSSL or Google, or your own; it follows the connection in use
- **WAN Access** to the web page, separately for IPv4 and IPv6
- **Ping from the Internet** answered or ignored, separately for IPv4 and IPv6

### Network and security
- **Networks**: LAN, guest and IoT networks, VLANs, and every VPN tunnel by name
- **CyberSecure**: Region Blocking by country, Parental Controls, Content Filter, encrypted DNS
- **Policy Engine**: zones, firewall policies, and routes that send chosen devices, addresses or domains through a chosen connection or VPN
- **File Sharing** from a USB drive: Samba, DLNA and WebDAV

### Management
- **One-click firmware updates** from this repository, checked every 6 hours, with optional automatic installs at a set time; or upload a file and choose what to keep
- **Search Settings**: type a setting's name (or a short one, such as DDNS or SSID); the result opens its page and marks it
- **Setup wizard** on first start; country, time zone (automatic from your connection), language and 12- or 24-hour clock
- Root password with a strength bar, SSH, scheduled restart
- Full LuCI and a root web terminal (LAN, Tailscale and your DDNS name)

## Install

1. Download `slate7pro-neophoenix-sysupgrade.bin` from [Releases](../../releases) and check its SHA-256.
2. Note the Wi-Fi signal and speed you get with GL.iNet's firmware at one or two places, to compare.
3. Install it with GL.iNet's recovery page, or from GL.iNet's web interface with **Keep Settings** off: [docs/recovery.md](docs/recovery.md).
4. Open **https://192.168.8.1** and set a password.

Later releases install from the dashboard (pre-releases are not offered there).

## How this repository works

NeoPhoenix has one source, in the [Beryl 7 repository](https://github.com/misal1337/gl-mt3600be-openwrt). This repository builds the Slate 7 Pro image from it (the branch or tag in `SOURCE`) and holds the Slate 7 Pro releases, so all routers get the same features and the same version numbers. The Slate 7 Pro's dashboard updater looks for its updates here.

OpenWrt 25.12 does not support the Slate 7 Pro yet (OpenWrt's development version does). The build adds the router's description from OpenWrt's development version to the 25.12 build tools.

## Credits

The web interface is based on Cortex from [g2425g-openwrt](https://github.com/dtechterminal/g2425g-openwrt) (GPL-2.0). Built on [OpenWrt](https://openwrt.org); the Slate 7 Pro's device tree is OpenWrt's. Licensed under GPL-2.0. "Slate" is a GL.iNet product name, used only to identify the hardware; not affiliated with GL.iNet, Tailscale, Amnezia or any ISP. Logo: [Phoenix logo concept](https://www.magnific.com/free-vector/phoenix-logo-concept_7335796.htm), designed by Freepik.
