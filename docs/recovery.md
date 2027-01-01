# GL.iNet Slate 7 Pro (GL-BE10000): installing, recovery, going back to GL.iNet firmware

> These steps follow [GL.iNet's own recovery guide](https://docs.gl-inet.com/router/en/4/faq/debrick/). Installing from GL.iNet's web interface has been done on a real Slate 7 Pro (GL.iNet firmware 4.8.8). The U-Boot recovery page has not been tried with NeoPhoenix on this router yet: if something differs on yours, please tell us in [Issues](../../../issues).

Nothing here needs the case opened or a serial (UART) cable. The Slate 7 Pro has a
recovery web page in its bootloader (U-Boot), and neither this firmware nor
GL.iNet's overwrites that bootloader: OpenWrt marks the bootloader and Factory
(Wi-Fi calibration) flash partitions read-only.

## The U-Boot recovery page (works from any state)

1. Use a PC with an Ethernet port (a USB Ethernet adapter works). Disconnect the PC
   from Wi-Fi and turn off any VPN on it.
2. Give the PC's Ethernet adapter a fixed address:
   - IP address **192.168.1.2**, subnet mask **255.255.255.0**, no gateway, no DNS.
   - Windows: Settings > Network & internet > Ethernet > IP assignment > Edit > Manual > IPv4.
3. Unplug the router's power. Connect the PC to the **LAN** port. Leave the WAN
   port and USB unconnected.
4. Press and hold the **Reset** button, then plug the power in while holding it.
5. Keep holding for about 5 seconds: a **5-second countdown appears on the
   touchscreen**. Release when it has finished.
6. Open **http://192.168.1.1** in a browser (use a private window if an old page
   is cached).
7. Choose the firmware file, upload it, and confirm. **Do not power off.** The
   router writes the image and restarts by itself, about 3 minutes.
8. Set the PC's Ethernet adapter back to automatic (DHCP).

## Installing this firmware

From GL.iNet's firmware, either:
- **GL.iNet's web interface** (tested) > System > Upgrade > Local Upgrade with
  `slate7pro-neophoenix-sysupgrade.bin`, **with "Keep Settings" turned off**;
- **or the U-Boot page** above, if GL.iNet's page refuses the file.

After about 3 minutes, open **https://192.168.8.1** (accept the certificate
warning: the certificate is made by the router itself). The setup wizard asks for
a root password first. The touchscreen should show its
pages about a minute after the start.

## Going back to GL.iNet firmware

1. Download a **stable** GL.iNet firmware for the Slate 7 Pro (GL-BE10000) from
   https://dl.gl-inet.com/ and check its SHA-256.
2. Flash it with the **U-Boot recovery page** above.
3. After about 3 minutes, set the PC back to DHCP and open **http://192.168.8.1**.
   The router is as new; all settings from this firmware are gone.
