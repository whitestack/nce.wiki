# Linux Guest Tools

* should work like in Citrix :registered: XenServer :registered:

## Install the Linux Guest Tools on an "unsupported" distro

Force the installer to a regular distro:

Example: `./install.sh -d Debian -m testing`

# Windows Guest Tools

```
See at the end of this page if you prefer to use the drivers from XenServer.
```

XCP-ng Windows Guest Tools are currently only availabe as a test version.

**Download**: https://github.com/xcp-ng/win-pv-drivers/releases

**Status of XCP-ng Client Tools for Windows 8.2.2-RC2**:

| Windows                                                                | PV-Drivers | Management Agent | VSS-Driver | Comment                                | Tested by / at |
| :---                                                                   |   :---:    |   :---:          |   :---:    | :---                                   | :---
| Windows 10 x64<br>(1803, Build 17134.345, german locale)               | working    | working          | not working |https://github.com/xcp-ng/xcp/issues/87 | [borzel](https://github.com/borzel), 28.10.2018 |
| Windows Server 2012 R2 x64<br>(Version 6.3, Build 9600, german locale) | working    | working          | not working          | https://github.com/xcp-ng/xcp/issues/87 | [borzel](https://github.com/borzel), 28.10.2018 |
| Windows Server 2016<br>(1607, Build 14393.2273, german locale)         | working    | not working      | not working | https://github.com/xcp-ng/xcp/issues/79, https://github.com/xcp-ng/xcp/issues/87 | [borzel](https://github.com/borzel), 28.10.2018 |
| Windows XP                                                             |     -      |       -          |    -       | Not Supported                          |


## Installing on fresh installed Windows

0. Please install **.Net 3.5**!
1. unpack the ZIP file
2. start setup.exe
3. follow the install wizard

**Note**: Restart can take a while if your windows is currently updating! Restart only occurs after windows has the updates finished.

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
7. Unpack ZIP file
8. Start setup.exe
9. Follow the install wizard

**Note**: Restart can take a while if your windows is currently updating! Restart only occurs after windows has the updates finished.

**Note2**: Also have a look at our [Troubleshooting Guide - Windows PV-Tools](https://github.com/xcp-ng/xcp/wiki/Troubleshooting#windows-management-agent--windows-pv-tools)!

## Workaround Steps (_only_ for 8.2.2-RC1)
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

# Using the Windows guest tools from Citrix

Those are not included in the guest tools ISO distributed with XCP-ng for legal reasons.

If you are using Xen Orchestra, you can switch the "Windows Update tools" advanced parameter on from the "Advanced" tab of the VM view. This will allow you to install the tools directly from Windows Updates. Reported to work best with Windows systems whose locale is `en_US`.

You can also extract the guest tools ISO from an existing XenServer installation (in `/opt/xensource/packages/iso/`)  or from XenServer's installation CD: it is inside the `xenserver-pv-tools` RPM that most good archiver tools are able to extract.
