# General

Here is our handy **3-Step-Guide**:

1. Check the [Logfiles](https://github.com/xcp-ng/xcp/wiki/Logfiles). Check your settings. [Read below](#topics)... if you already did, proceed to Step 2.
2. Get help at our [Forum](https://xcp-ng.org/forum) or get help at IRC _#xcp-ng_ on [Freenode](https://webchat.freenode.net) and provide as much information as you can:
    * ☑️ What did you **exactly** do to expose the bug?
    * :rocket: XCP-ng Version
    * :desktop_computer: Hardware
    * :factory: Infrastructure
    * :newspaper_roll: Logfiles
    * :tv: Screenshots
    * :stop_sign: Errormessages
3. Share your solution ([forum](https://xcp-ng.org/forum), [wiki](https://github.com/xcp-ng/xcp/wiki)) - others can benefit from your experience.
    * And we are therefore officially proud of you! :heart: 

# Topics

* [Common Problems](#common-problems)
* [Windows Management Agent / Windows PV-Tools](#windows-management-agent--windows-pv-tools)
* [After Upgrade](#after-upgrade)

# Common Problems


### Blank screen (on a linux VM)

#### Cause
Your VM booted just fine. You see a blank console because of driver related issues.

#### Quick Solution
please try to
* press `ALT` + `right Arrow` to switch to next console
* press `TAB` to escape boot splash
* press `ESC`

#### Solution (draft! has to be tested/validated)

* Blacklisting (Source: https://xcp-ng.org/forum/post/1707)
> Usually, when you install a recent distro in PVHVM (using other media) and you get a blank screen, try blacklisting > by adding the following in your grub command at the end
>
> modprobe.blacklist=bochs_drm  

***

### Error: "VM not in expected power state"

#### Cause
The XAPI database think's that the VM is On / Off. But this are fake news ;-)

#### Solution
Restart toolstack on CLI with the command `xe-toolstack-restart`. This just restarts the management services, all running VMs are untouched.


# Windows Management Agent / Windows PV-Tools

### I got the error message "Windows Management Agent failed to install" directly after installing it

#### Cause
The PV-Drivers you installed are not loaded yet. This is normal. You have to restart your Windows to do so. But we don't know yet why this error message apears.

#### Solution
Restart your Windows and login in as administrative user. Follow the next message boxes, sometimes you have to reboot up to 3 times.

***

### The Management Agent Installer was executed, but the PV-Drivers are not installed in the Device Manager

#### Causes and Solutions
##### Cause a) There can be leftovers from old Citrix XenServer Client Tools.
1. remove any xen*.* files from `C:\Windows\system32` like
    * xenbus_coinst_7_2_0_51.dll
    * xenvbd_coinst_7_2_0_40.dll
    * xenbus_monitor_8_2_1_5.exe
    * and similiar `xen*_coinst` and `xen*_monitor` files
2. remove any leftover `XenServer` devices from device manager, also display hidden `XenServer` devices and remove them!
    * To show hidden devices in Device Manager: `View -> Show Hidden Devices`

##### Cause b) ?!? (Don't know why the installer did not fire)
* start `CMD` in administrative mode
* cd to `C:\Program Files\XCP-ng\XenTools`
* execute `InstallAgent.exe DEFAULT`

After that the drivers should install and a messagebox should request a reboot.

***

### Upgrading from XenTools 6.x to XCP-ng-Client-Tools-for-Windows-8.2.1-beta1 and get the error message "Windows Management Agent failed to install" directly after installing it

#### Cause and solution: 

1. To upgrade XenTools 6.x to XCP-ng Client Tools, no need to uninstall or do manual driver clean up. 

2. Run XCP-ng-Client-Tools-for-Windows-8.2.1-beta1\Setup.exe As Administrator, it will be reported with the error message "Windows Management Agent failed to install".
    
3. Reboot
  
4. Start `CMD` in administrative mode,
   * `cd C:\Program Files\XCP-ng\XenTools`
   * `InstallAgent.exe DEFAULT`

5. Tick Trust Vates, Install and Reboot
6. Run XCP-ng-Client-Tools-for-Windows-8.2.1-beta1\Setup.exe again As Administrator then click repair then reboot.

Virtualization state will be shown as I/O optimized and Management Agent installed.

***

### I installed the Client Tools. XCP-ng Center says that I/O is optimized but my network card is not (correct) installed and the Management Agent is (also) not working.

##### Cause
???

#### Possible Solution
* Clean your system from `Citrix Client Tools` _AND_ `XCP-ng Client Tools` to create a clean state.
* Then install the Client Tools from scratch.

[This Guide](https://github.com/xcp-ng/xcp/wiki/Guest-Tools#upgrade-from-citrix-registered-xenserver-registered-client-tools) may help you through the process.


# After Upgrade

### The Server stays in Maintenance Mode

#### Causes and Solutions
* You enabled the maintanance mode and forgot about it.
    * No big deal, just exit maintenance mode :-)
* The server is still booting.
    * Take your time and let him boot up :-) this takes sometimes some time, but typically not longer than some minutes.
* A Storage Repository (SR) could not be attached.
    * Check the coressponding disk(s), network(s) and setting(s). Follow the [3-Step-Guide](#general).
* There is a serious problem.
    * Follow the [3-Step-Guide](#general). 

***

### Some of my VMs do not start. Error: "This operation cannot be performed because the specified virtual disk could not be found."

#### Cause
It's mostly releated to an inserted iso that is no longer accessible.

#### Solution
Eject the iso on those VM's.

***

### I had some scripts/tools installed and after the upgrade all is gone! Help!

#### Cause
XCP-ng iso upgrade is a reinstall that saves only your XAPI database (Settings/VM Metadata).
But it also creates a full backup of your previous XCP-ng/XenServer installation on a second partition, in most cases it's /dev/sda2.

#### Solution
To access the backup (with all your tools and modifications) just mount the backup partition (mostly /dev/sda2) and copy your data back.

***

### After upgrading my XCP-ng host is unstable, network card freezes, kernel errors, etc.

#### Causes and Solutions

* Maybe your hardware got an issue
    * Check caps on your mainboard
    * Check power supply
    * Check cables
    * Check drives SMART values with something like `smartctl -A /dev/sda` ([Smartmontools](https://www.smartmontools.org))
    * Check memory with something like [Memtest86+](https://www.memtest.org)
* Maybe your firmware got an issue
    * update BIOS
    * update network card firmware
    * update raid controller / HBA firmware
    * update system firmware
* Maybe we (or upstream Citrix XenServer) removed/updated something.
    * Please check our [[HCL|Hardware-Compatibility-List-(HCL)]].
    * Follow the [3-Step-Guide](#general).