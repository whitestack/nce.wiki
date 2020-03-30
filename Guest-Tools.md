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

# FreeBSD / OpenBSD guest tools

On FreeBSD / OpenBSD, the xen drivers are also already part of the kernel.

The `install.sh` script doesn't support those systems, but there are ways to install the management agent anyway.

* For FreeNAS: see [[Installing the xe guest utilities in FreeNAS]]
* For others: search [the forum](https://xcp-ng.org/forum). See for example [this thread](https://xcp-ng.org/forum/topic/2582/guest-tools-for-openbsd). 

# Windows guest tools
**(Do not modify this title: it is used in the guest tools ISO's README)**

Windows guests need both the device drivers and the management agent. The device drivers bring optimized I/O performances. The management agent brings more manageability of the VM from XCP-ng.

## Citrix tools vs XCP-ng tools

There exists two different set of tools that you can use on your VMs: the official tools from Citrix Hypervisor, or the fully open-source tools from XCP-ng. Both work well. The important point is **not to mix them in the same VM**.

Citrix tools:
* :heavy_plus_sign: Benefit from all the testing by Citrix QA team.
* :heavy_plus_sign: The drivers can be updated through Windows Update.
* :heavy_minus_sign: Proprietary, closed-source.

XCP-ng tools:
* :heavy_plus_sign: Fully open-source.
* :heavy_plus_sign: Maintained by the XCP-ng project.
* :heavy_plus_sign: :heavy_minus_sign: The sources for the drivers are from the Xen project directly, without additional Citrix patches. This is good, but it may be that in some specific situations Citrix drivers behave better (None known at the moment).
* :heavy_minus_sign: The sources for the management agent are older than that of Citrix (they have stopped updating github a while ago).
* :heavy_minus_sign: Maintained by one overloaded community member until Vates finds a developer to hire or contract with in order to maintain them more efficiently.
* :heavy_minus_sign: Won't transparently replace existing Citrix tools. You need to remove Citrix tools first if they are present, in order to install XCP-ng tools.

It's now up to you to choose.

## XCP-ng Windows Guest Tools
Drivers built by the XCP-ng community.

**Download**: https://github.com/xcp-ng/win-pv-drivers/releases

Stability and testing status: [[Windows guest tools community testing]].

### How to know if tools are already installed and working

The VM needs to be running for this test.

#### From Xen Orchestra
* Management agent + device drivers: XO displays "Hardware virtualization with paravirtualization drivers enabled (PVHVM)"
* Device drivers alone: Xen Orchestra is currently (2020-03-30) unable to detect if the device drivers are installed if the management agent is not installed either. See https://github.com/vatesfr/xen-orchestra/issues/4783. If it displays "No tools detected", it is still possible that the device drivers are present.

#### From XCP-ng Center
* Device drivers: the mention "I/O optimized" will be visible in VM details
* Management Agent: the mention "Management Agent" will be visible in VM details.

#### From command line
For VMs created in the recent years:
* Device drivers: `xe vm-param-get param-name=PV-drivers-detected uuid={VM-UUID}`
* Management agent: `xe vm-param-get param-name=PV-drivers-version uuid={VM-UUID}` (ok if not empty)

### Installing on fresh installed Windows

#### Prerequisite: Disable "Windows Update tools"
The first step, before the VM creation and first start, is to make sure than Windows Update is not going to install Citrix tools automatically at first boot. This behaviour is governed by the "Windows Update tools" parameter in a VM's advanced view. It must be off.

Before creating the VM:
* Make sure you are not creating it from a custom template than has the "Windows Update tools enabled.
* :warning: Do not create it from XCP-ng Center. XCP-ng Center automatically enables that option when the license allows it (and in XCP-ng the license always allows it...). This behaviour may be modified in the future.

Before starting the VM:
* Check the value of "Windows Update tools" in the Advanced tab of your VM in Xen Orchestra.

If you already started the VM with the option on, then the Citrix drivers have been installed automatically. Restart from scratch or see below how to remove them.

Tip: you can also check the value of the parameter from the command line.
```
xe vm-param-get param-name=has-vendor-device uuid={VM-UUID}
```

`True` means that it's active, `False` that it isn't. It needs to be `False`.

#### Install the XCP-ng drivers
1. unpack the ZIP file
2. start setup.exe
3. follow the install wizard

**Note**: Restart can take a while if your windows is currently updating! Restart only occurs after windows has the updates finished.

4. after restart one of two messages should pop up
    * request for restart <- just restart!
    * Management Agent installed successfully <- enjoy :-)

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
