For the full discussion about ZFS in XCP-ng, see this forum thread: https://xcp-ng.org/forum/topic/152/testing-zfs-with-xcp-ng

We introduced experimental ZFS support in XCP-ng 7.5.

This is experimental, use at your own risks!

## Installation
To make it work, you need to install experimental patched versions of `blktap` and `vhd-tool` from the `xcp-ng-extras` repository:

```
yum install --enablerepo="xcp-ng-extras" blktap vhd-tool 
```
Also install ZFS packages built for XCP-ng:
```
yum install --enablerepo="xcp-ng-extras" kmod-spl-4.4.0+10 kmod-zfs-4.4.0+10 spl zfs
```

Then run:

```depmod -a```

And

```modprobe zfs```

More info about how to test on https://xcp-ng.org/2018/08/03/xcp-ng-with-zfs/

## Setup

**Help needed to write this part**

## Downgrading
If you need to go back to the base versions of blktap and vhd-tool: `yum downgrade blktap vhd-tool`
ZFS will not work correctly anymore, though!

## Updates
Once installed, note that future updates of the blktap and vhd-tool packages will still get installed from the `base` repository, not from `extras`, unless you activate the `extras` repository for updates. So you will have to run the above `yum install` command again after an update of `blktap` and/or `vhd-tool`. If you choose to activate the `extras` repository for updates, any package that has an experimental version in `extras` will get installed instead of that of `base`.

ZFS kmod packages will also need to be updated when the kernel is updated to a new version (this will probably happen at version 8.0, but maybe sooner...). It's a good idea to regularly check what packages would `yum update --enablerepo='xcp-ng-extras'` update, then decide which ones you need.
