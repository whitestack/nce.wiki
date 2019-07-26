As every hand-updated list, this list below can quickly become obsolete or incomplete, so also check this: https://github.com/xcp-ng/xcp/issues

Some hardware related issues are also described in [this page](https://github.com/xcp-ng/xcp/wiki/Hardware-Compatibility-List-(HCL)).

## Cross-pool live migration from XenServer < 7.1

Live migrating a VM from an old XenServer can sometimes end with an error, with the following consequences:
* The VM reboots
* It gets duplicated: the same VM uuid (and usually its VDIs too) is present both on the sender and the receiver host. Remove it from the receiver host.

Would require a hotfix to the old XenServer, but since those versions are not supported anymore, Citrix won't develop one.

Reference: https://bugs.xenserver.org/browse/XSO-938

## Dell servers do not get the best partitioning

Due to the presence of the diagnostic partition on Dell servers, the installer does not create all partitions, so for example there's no dedicated /var/log partition (side-effect: log rotation switches to aggressive mode, so old logs are deleted quickly, sometimes even the same day!).

Reference: https://github.com/xcp-ng/xcp/issues/149

## Installation on software RAID may fail on previously used disks

Sometimes the presence of old `mdadm` metadata on the disks cause the installer to fail creating the software RAID. Zeroing the disks fixes it.

Reference: https://github.com/xcp-ng/xcp/issues/107

## Installer crashes on some hardware with AMD Ryzen APUs

The installer for XCP-ng 8.0 gives an error on some hardware. Reducing the maximum amount of memory allocated to the installer workarounds it.

Reference: https://github.com/xcp-ng/xcp/issues/206

## XCP-ng Center 7.4.0 and newer

No help files (https://github.com/xcp-ng/xenadmin/issues/20)

## Boot process stalled between splash screen and xconsole in XCP-ng < 8.0

Host boot process is stalled by 70 seconds between splash screen and xconsole. At that point some non critical messages from dmesg are shown e.g.:

```
mce: Unable to init device /dev/mcelog (rc: -16)
systemd[1]: Failed to insert module 'autofs4'
sd 0:1:0:0: [sda] No Caching mode page found
sd 0:1:0:0: [sda] Assuming drive cache: write through
```

Stall is caused by a faulty `ntpdate.service`. If this bothers you too much, you can speed up the boot process by running `systemctl disable ntpdate.service` (`ntpd.service` is still enabled which should handle clock syncing).

Reference: https://github.com/xcp-ng/xcp/issues/216

This is fixed in XCP-ng 8.0

## Some people report difficulties booting Windows XP VMs
Others report success instead.

* https://xcp-ng.org/forum/topic/1361/windows-xp-guest-wont-boot-after-upgrade-von-xenserver-6-5-to-xcp-ng-7-6
* https://github.com/xcp-ng/xcp/issues/247

Not exactly a bug since XP is not officially supported as a guest OS, but some people still need those VMs for legacy lock-in software and/or hardware.