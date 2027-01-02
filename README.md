# NeoPhoenix for the Slate 7 Pro

> **Slate 7 Pro (GL-BE10000)** firmware. NeoPhoenix for the other routers: [Beryl 7 (GL-MT3600BE)](https://github.com/misal1337/gl-mt3600be-openwrt), [Beryl AX (GL-MT3000)](https://github.com/misal1337/gl-mt3000-openwrt) and [Flint 2 (GL-MT6000)](https://github.com/misal1337/gl-mt6000-openwrt). The images are not interchangeable.

> [!NOTE]
> **Tested on one Slate 7 Pro so far**: see [what is tested and what is not](#tested-so-far). 3.14 is the first full release for this router.
>
> - You install it at your own risk, without any warranty. It may affect GL.iNet's warranty.
> - Before you start, read [how to recover the router](docs/recovery.md) and download GL.iNet's own firmware, so you can go back.
> - Please report what does not work in [Issues](../../issues).

**[Download NeoPhoenix 4.0 for the Slate 7 Pro](https://github.com/misal1337/gl-be10000-openwrt/releases/download/v4.0/slate7pro-neophoenix-sysupgrade.bin)** (29 MB)

[Release notes and SHA-256](https://github.com/misal1337/gl-be10000-openwrt/releases/tag/v4.0) · [How to install](#install) · [All releases](https://github.com/misal1337/gl-be10000-openwrt/releases)

Open-source firmware for the **GL.iNet Slate 7 Pro (GL-BE10000)** travel router: OpenWrt with a clean, familiar web interface. No GL.iNet software and no cloud services: the router contacts only what you turn on. Free, with updates from this page's releases.

![NeoPhoenix dashboard](https://raw.githubusercontent.com/misal1337/gl-mt3600be-openwrt/main/docs/screenshots/1-dashboard.png)

<sub>The dashboard, shown on a Beryl 7. Public addresses and names are blurred or removed. [More screenshots](https://github.com/misal1337/gl-mt3600be-openwrt#screenshots)</sub>

## On the Slate 7 Pro

The Slate 7 Pro has the Beryl 7's processor and ports, so it runs the same NeoPhoenix, plus:

- **The touchscreen**, with your connections, VPNs and Tailscale on it: see [Touchscreen](#touchscreen)
- **6 GHz Wi-Fi**. After installing, the networks are **"Slate 2.4G"**, **"Slate 5.0G"** and **"Slate 6G"**, without a password (6 GHz uses Enhanced Open, which is encrypted). Set a password after logging in.
- **2.5G WAN and 2.5G LAN**, and the **USB-C 3.0 port** for 4G/5G modems, phone tethering, USB Ethernet adapters and drives
- The fan follows the router's temperature

### Not yet
- Wi-Fi 7 Multi-Link Operation (MLO) is not set up by the web interface

## Tested so far

On one Slate 7 Pro, with NeoPhoenix 3.13 to 3.18:

| Tested, works | Not tested yet |
|---|---|
| Installing from GL.iNet's web interface (firmware 4.8.8), with **Keep Settings** off | Installing, or going back to GL.iNet's firmware, with the U-Boot recovery page |
| Updating with all settings kept, and from 3.18 on with Flows, usage and graphs too | 4G/5G modems other than the RM520N-GL |
| An image for another router (Beryl 7, Flint 2) is refused | USB drives and USB Ethernet adapters |
| Wi-Fi: all three bands (2.4, 5 and 6 GHz) start | Wi-Fi speed and range compared with GL.iNet's firmware |
| WAN and LAN ports link at 2.5G | Full speed through the WAN and LAN ports |
| Touchscreen: display, touch and its pages, and 40 minutes of changing pages with steady memory | The touchscreen during a real failover |
| WireGuard and AmneziaWG VPNs: six, one at a time with all traffic, no leaks found; Kill Switch; Tailscale | OpenVPN and ZeroTier on this router |
| Repeater on a 6 GHz network (320 MHz), back in under a minute after a restart | Failover with the WAN cable unplugged |
| A 5G modem by USB (RM520N-GL), with its signal on the web page and the touchscreen; the fan runs, with normal temperatures | The side switch; Repeater priorities with real networks |

Tried something from the right column? Tell us in [Issues](../../issues), whether it worked or not.

## Touchscreen

<table>
<tr><td align="center"><img src="docs/touchscreen/dashboard.png" width="260" alt="Dashboard"><br><sub>Dashboard</sub></td><td align="center"><img src="docs/touchscreen/vpn.png" width="260" alt="VPN"><br><sub>VPN</sub></td><td align="center"><img src="docs/touchscreen/tailscale.png" width="260" alt="Tailscale"><br><sub>Tailscale</sub></td></tr>
<tr><td align="center"><img src="docs/touchscreen/standby.png" width="260" alt="Standby clock"><br><sub>Standby clock</sub></td><td align="center"><img src="docs/touchscreen/dashboard-light.png" width="260" alt="Dashboard with one connection"><br><sub>Dashboard with one connection</sub></td><td align="center"><img src="docs/touchscreen/wifi.png" width="260" alt="Wi-Fi"><br><sub>Wi-Fi</sub></td></tr>
<tr><td align="center"><img src="docs/touchscreen/interfaces.png" width="260" alt="Interfaces"><br><sub>Interfaces</sub></td><td align="center"><img src="docs/touchscreen/brightness.png" width="260" alt="Brightness and theme"><br><sub>Brightness and theme</sub></td><td align="center"><img src="docs/touchscreen/standby-light.png" width="260" alt="Standby clock, light theme"><br><sub>Standby clock, light theme</sub></td></tr>
</table>

<sub>Sample data: the providers, names and addresses are made up.</sub>

- **Dashboard**: time, date and up to three Internet connections with the provider's name and logo. Tap one for its IPv4, IPv6, DNS and uptime. A VPN in use is shown next to them, with a switch to turn it off.
- **Standby clock**: time, date, traffic, and the logo of what carries it: your VPN, or the provider in use. It follows a failover, and a red globe means no Internet.
- **VPN**: switch between up to five VPNs, the ones you pin on the VPN page of the web interface
- **Tailscale**: on or off, its addresses, the home relay, and the exit node to use
- **Wi-Fi**: each network on or off, and QR codes to join
- **5G Modem**: with a supported 4G/5G modem connected, its model, network, band and signal. Without one, the page is not there.
- **More pages**: traffic, radios, interfaces, ports, system and restart
- **Dark and light theme**, and **Blur IPs** for the screen, on the Brightness page. Blur IPs on the Display is also in the web interface's user menu.

### Using it

| To | Do this |
|---|---|
| Change the page | Swipe left or right |
| Show the standby clock | Tap the time or date on the dashboard, or the title at the top of any other page (or its padlock). It also comes by itself after 10 minutes without a touch. |
| Leave the standby clock | Tap once, or swipe left |
| Turn the screen off | Tap the standby clock three times |
| Turn it on again | Tap three times |

**Screen Night Mode** turns the screen off at night, from 23:00 to 06:00 or at the times you choose: Settings > Management > Schedules in the web interface. It is off until you turn it on. At night a tap wakes the screen, and it goes dark again 5 minutes after the last touch.

If the screen stays dark or touch does not work, the router still works: please open an issue with the output of `logread | grep neophoenix-panel`. The screen's software is based on [blogic's glinet-panel-ui](https://github.com/blogic/glinet-panel-ui).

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
3. Install it from GL.iNet's web interface (System > Upgrade > Local Upgrade) with **Keep Settings** off, or with the U-Boot recovery page if that refuses the file: [docs/recovery.md](docs/recovery.md).
4. Open **https://192.168.8.1** and set a password.

Later releases install from the dashboard.

## How this repository works

NeoPhoenix has one source, in the [Beryl 7 repository](https://github.com/misal1337/gl-mt3600be-openwrt). This repository builds the Slate 7 Pro image from it (the branch or tag in `SOURCE`) and holds the Slate 7 Pro releases, so all routers get the same features and the same version numbers. The Slate 7 Pro's dashboard updater looks for its updates here.

OpenWrt 25.12 does not support the Slate 7 Pro yet (OpenWrt's development version does). The build adds the router's description from OpenWrt's development version to the 25.12 build tools.

## Support this project

NeoPhoenix is free and stays free. If it is useful to you, you can [buy me a coffee with PayPal](https://www.paypal.com/paypalme/misal1337). Donations are optional and unlock nothing extra.

## Credits

The web interface is based on Cortex from [g2425g-openwrt](https://github.com/dtechterminal/g2425g-openwrt) (GPL-2.0). Built on [OpenWrt](https://openwrt.org); the Slate 7 Pro's device tree is OpenWrt's. Licensed under GPL-2.0. "Slate" is a GL.iNet product name, used only to identify the hardware; not affiliated with GL.iNet, Tailscale, Amnezia or any ISP. Logo: [Phoenix logo concept](https://www.magnific.com/free-vector/phoenix-logo-concept_7335796.htm), designed by Freepik.
