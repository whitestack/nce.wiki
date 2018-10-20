# Linux Guest Tools

* should work like in Citrix :registered: XenServer :registered:

# Windows Guest Tools

Download: https://github.com/xcp-ng/win-pv-drivers/releases

## Installing on fresh installed Windows

1. Unpack ZIP file
2. start setup.exe
3. follow the install wizard

## Upgrade from Citrix :registered: XenServer :registered: client tools

1. Uninstall Citrix :registered: XenServer :registered: Clienttools
2. Reboot
3. Uninstall `XenServer PV`-Drivers in Device Manager in following order (reboots may be needed):
    * `XenServer PV Network Device` (one ore more Devices)
    * `XenServer PV Storage Host Adapter`
    * `XenServer PV Network Class`
    * `XenServer PV Bus (c000)`
    * `XenServer PV Bus (0002)` or `XenServer PV Bus (0001)`
4. Reboot
5. check that you see 2 unknown devices named:
    * `SCSI-Controller` - PCI-Device ID `5853:0002`
    * `????` - PCI-Device Id `5853:c000`
6. follow [Installing on fresh installed Windows](#installing-on-fresh-installed-windows)