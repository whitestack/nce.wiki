XCP-ng needs guest tools to be installed in the VMs in order to communicate with the guest operating system. This brings better performance and is required for various features.

In short: *always install the guest tools to your VMs*.

The tools are made of two main components:
* kernel drivers for the OS
* a management agent


# Linux Guest Tools

Xen guest drivers have been built-in in the linux kernel for many years. All currently supported linux flavours include them.

So all we need it to install the management agent.

## Supported distros

Here's the procedure for supported distros (Debian, Ubuntu, CentOS, RHEL, SLES...).

* Attach the guest tools ISO to the guest from Xen Orchestra, XCP-ng Center or using `xe`.
* Then inside the VM, as root:
```
mount /dev/cdrom /mnt
bash /mnt/Linux/install.sh
umount /dev/cdrom
```
* Eject the guest tools ISO

If a message asks you to reboot the VM, ignore it. That's an old message from back when it was needed to install a kernel module in addition to the management agent. We'll get rid of it at some point.

## Install the Linux Guest Tools on an "unsupported" distro

If you have an "unsupported" distro based on Debian or Ubuntu (like TurnKey Linux for example) the install script will fail to detect it and refuse to install. On these "unsupported" .deb based distros you can override the detection and force the tools to install by using:
```
bash /mnt/Linux/install.sh -d debian -m 9
```

If you have an "unsupported" distro based on Fedora or RHEL/CentOS (like FreePBX for example) the install script will fail to detect it and refuse to install. On .rpm based distros you can override the detection and force the tools to install by using:
```
bash /mnt/Linux/install.sh -d rhel -m 7
```

The likeliness for the installation to work correctly will depend on how far those distros differ from their "parent".

## Misc
* [[Installing the xe guest utilities in FreeNAS]]

# Windows guest tools
**(Do not modify this title: it is used in the guest tools ISO's README)**

For Windows guests, you can either use the guest drivers and tools build by the XCP-ng community, or [use the official XenServer/Citrix Hypervisor drivers](https://github.com/xcp-ng/xcp/wiki/Guest-Tools#using-the-windows-guest-tools-from-citrix) which are compatible with XCP-ng.

## XCP-ng Windows Guest Tools
Drivers built by the XCP-ng community.

If you choose to use those, make sure to uncheck "Windows Update tools" in the Advanced tab of your VM in Xen Orchestra. Else you may end-up with both our tools and the Citrix ones, which is not good.

**Download**: https://github.com/xcp-ng/win-pv-drivers/releases

### State of 8.2.2.200-RC1 (and 8.2.2-beta)

| Windows                                                                | PV-Drivers | Management Agent | VSS-Driver | Comment                                | Tested by / at |
| :---                                                                   |   :---:    |   :---:          |   :---:    | :---                                   | :---
| Windows 10 Pro x64<br>(1803, Build 17134.112, German locale)         | Working    | Working          | ? | **Install the latest Windows Updates before installing the Guest Tools!** (https://xcp-ng.org/forum/topic/1690/windows-10-1803-crash-with-installed-guest-tools)| [borzel](https://github.com/borzel), 19.07.2019 |
| Windows 10 Pro x64<br>(1903, Build 18362.207, German locale)         | Working    | Working          | ? | | [borzel](https://github.com/borzel), 30.06.2019 |
| Windows Server 2016 Standard (Desktop)<br>(1607, Build 14393.1884, German locale)| Working    | Working          | ? | | [borzel](https://github.com/borzel), 30.06.2019 |
| Windows Server 2019 Standard (Core)<br>(1903, Build 18362.175, German locale)| Working    | Working          | ? | | [borzel](https://github.com/borzel), 30.06.2019 |
| Windows XP                                                             |     -      |       -          |    -       | Not Supported                          |


### State of 8.2.1-beta1

| Windows                                                                | PV-Drivers | Management Agent | VSS-Driver | Comment                                | Tested by / at |
| :---                                                                   |   :---:    |   :---:          |   :---:    | :---                                   | :---
| Windows Server 2016<br>(1607, Build 14393.2273, German locale)         | Working    | Working          | ? | https://github.com/xcp-ng/xcp/issues/87 | [borzel](https://github.com/borzel), 19.11.2018 |
| Windows Server 2019 Core<br>(LTSC, Build 10.0.17763.0, French locale)         | Working    | Working          | Probably (VSS state OK) | [Testing results on the forum (Core)](https://xcp-ng.org/forum/topic/636/beta-release-xcp-ng-windows-client-tools-8-2-1-beta1/41) | [ruskofd](https://github.com/ruskofd), 05.05.2019 |
| Windows Server 2019 Desktop Experience<br>(LTSC, Build 10.0.17763.0 French locale)         | Working    | Working          | Probably (VSS state OK) | [Testing results on the forum (Desktop Experience)](https://xcp-ng.org/forum/topic/636/beta-release-xcp-ng-windows-client-tools-8-2-1-beta1/39) | [ruskofd](https://github.com/ruskofd), 04.05.2019 |
| Windows XP                                                             |     -      |       -          |    -       | Not Supported                          |


### Installing on fresh installed Windows

1. unpack the ZIP file
2. start setup.exe
3. follow the install wizard

**Note**: Restart can take a while if your windows is currently updating! Restart only occurs after windows has the updates finished.

4. after restart one of two messages should pop up
    * request for restart <- just restart!
    * Management Agent installed successfull <- enjoy :-)

### Upgrade from Citrix :registered: XenServer :registered: client tools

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
    * `Base System Device` - PCI-Device ID `5853:c000`
7. Unpack ZIP file
8. Start setup.exe
9. Follow the install wizard

**Note**: Restart can take a while if your windows is currently updating! Restart only occurs after windows has the updates finished.

**Note2**: Also have a look at our [Troubleshooting Guide - Windows PV-Tools](https://github.com/xcp-ng/xcp/wiki/Troubleshooting#windows-management-agent--windows-pv-tools)!

## Using the Windows guest tools from Citrix

Those are not included in the guest tools ISO distributed with XCP-ng for legal reasons.

If you are using Xen Orchestra, you can switch the "Windows Update tools" advanced parameter on from the "Advanced" tab of the VM view. This will allow you to install the tools directly from Windows Updates. Currently only works with Windows systems whose locale is `en_US` (see this [upstream bug report](https://bugs.xenserver.org/browse/XSO-951)).

You can also extract the guest tools ISO from an existing XenServer host (in `/opt/xensource/packages/iso/`) or from XenServer's installation CD: it is inside the `xenserver-pv-tools` RPM that most good archiver tools are able to extract.

***
