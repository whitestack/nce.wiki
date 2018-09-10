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
Once installed, note that future updates of the blktap and vhd-tool packages will still get installed from the `base` repository, not from `extras`. To avoid this and also to benefit from updates to the other zfs-related packages (which could be mandatory in case of some kernel updates for example):
* Option 1, run the above `yum install` commands again after every [[system update|Updates howto]], especially if they involve `blktap`, `vhd-tool` or a kernel with a newer version number. It's also a good idea to regularly check what packages would `yum update --enablerepo='xcp-ng-extras'` update, then decide which ones you need.
* Option 2; activate the `xcp-ng-extras` repository for updates. But then you must be aware that any package that has an experimental version in `extras` will get installed instead of that of `base` when you update.

## Limitations
I is not yet possible to import, migrate or export a VDI to/from a ZFS SR.