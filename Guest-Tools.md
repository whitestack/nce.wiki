# Linux Guest Tools

* should work like in Citrix :registered: XenServer :registered:

# Windows Guest Tools

Download: https://github.com/xcp-ng/win-pv-drivers/releases

## Installing on fresh installed Windows

1. Unpack ZIP file
2. start setup.exe
3. follow the install wizard

## Upgrade from Citrix :registered: XenServer :registered: client tools

0. Make a snapshot so you can Rollback! Windows can get unstable/unbootable!
1. Uninstall Citrix :registered: XenServer :registered: Clienttools
2. Reboot
3. Uninstall `XenServer PV`-Drivers in Device Manager in following order (reboots may be needed):
    * `XenServer PV Network Device` (one ore more Devices)
    * `XenServer PV Storage Host Adapter`
    * `XenServer PV Network Class`
    * `XenServer Interface`
    * `XenServer PV Bus (c000)`
    * `XenServer PV Bus (0002)` or `XenServer PV Bus (0001)`
4. Reboot
5. Check that you see these two unknown device in Device Manager:
    * `SCSI-Controller` - PCI-Device ID `5853:0002`
    * `Basissystemgerät` (don't know it's english name) - PCI-Device ID `5853:c000`
6. Unpack ZIP file
7. Start setup.exe
8. Follow the install wizard

#### Workaround Steps _only_ for 8.2.2-RC1
9. Change to directory `C:\Program Files\XCP-ng\XenTools\Drivers`
10. Install all drivers (choose the right bitness) by left click on the .inf-file -> Install
11. Reboot and/or follow the instructions in the messageboxes
12. You are done if you see all these devices:
    * `XCP-ng PV Network Device` (one ore more Devices)
    * `XCP-ng PV Storage Host Adapter`
    * `XCP-ng PV Network Class`
    * `XCP-ng Interface`
    * `XCP-ng PV Bus (c000)`
    * `XCP-ng PV Bus (0002)` or `XCP-ng PV Bus (0001)`
13. Yehaaa! (optional)