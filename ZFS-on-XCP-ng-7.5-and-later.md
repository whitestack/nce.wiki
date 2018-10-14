For the full discussion about ZFS in XCP-ng, see this forum thread: https://xcp-ng.org/forum/topic/152/testing-zfs-with-xcp-ng

We introduced experimental ZFS support in XCP-ng 7.5.

This is experimental, use at your own risks!

## ZFS Knowledge

* Wikipedia: https://en.wikipedia.org/wiki/ZFS
* OpenZFS Basisc: https://www.youtube.com/watch?v=MsY-BafQgj4
* Blog full of usefull information: http://www.zfsbuild.com

## Planning

Consider to assign more RAM to Dom0 because ZFS (in standard configuration) uses half the RAM as cache!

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

For documentation purposes we assume you want the four drives `/sdv/sdb`, `/dev/sdc`, `/dev/sdd` and `/dev/sde` put into a RAID10 like ZFS pool called `tank`. But of course you can create the ZFS pool as you want (mirror, RAID-Z/Z2/Z3, single disk for testing, with SSD-caches ... it's entirely up to you.)

### 1.) Create the pool

```
zpool create tank mirror /dev/sdb /dev/sdc mirror /dev/sdd /dev/sde
```

If you use 4K drives (aka Advanced Format)

```
zpool create -o ashift=12 tank mirror /dev/sdb /dev/sdc mirror /dev/sdd /dev/sde
```

### 2.) Create a dataset

```
zfs create tank/zfssr
```

### 3.) Set some options (optional)

* disable sync to disk for better performance: `zfs set sync=disabled tank/zfssr`
    * `zfs_txg_timeout` defaults to `5 seconds`, so data is **always** synced every 5 seconds
    * see also [ZFS module parameter](#zfs-module-parameter)
* turn on (cheap but effective) compression: `zfs set compress=lz4 tank/zfssr`
* don't log accesstime for better performance: `zfs set atime=off tank/zfssr`

### 4.) Create Storage Repository

```
xe sr-create host-uuid=YOUR_HOST_UUID name-label=zfssr type=file other-config:o_direct=false device-config:location=/tank/zfssr
```

## Monitor your pool

Status of your pool
```
zpool status
```

Performance of your pool
```
zpool iostat -v 1
```

## Downgrading
If you need to go back to the base versions of blktap and vhd-tool: `yum downgrade blktap vhd-tool`
ZFS will not work correctly anymore, though!

## Updates
Once installed, note that future updates of the blktap and vhd-tool packages will still get installed from the `base` repository, not from `extras`. To avoid this and also to benefit from updates to the other zfs-related packages (which could be mandatory in case of some kernel updates for example):
* Option 1, run the above `yum install` commands again after every [[system update|Updates howto]], especially if they involve `blktap`, `vhd-tool` or a kernel with a newer version number. It's also a good idea to regularly check what packages would `yum update --enablerepo='xcp-ng-extras'` update, then decide which ones you need.
* Option 2; activate the `xcp-ng-extras` repository for updates. But then you must be aware that any package that has an experimental version in `extras` will get installed instead of that of `base` when you update.

## ZFS module parameter

Documentation of all parameters: `man zfs-module-parameters`

#### Read a parameter

You can read the current value of a paramter via `cat /sys/module/zfs/parameters/<parameter_name>`

Example: `cat /sys/module/zfs/parameters/zfs_txg_timeout` -> should output `5` (with default settings)

#### Modify a parameter

On the fly:
* `echo <new_value> > /sys/module/zfs/parameters/<parameter_name>`
* Example: `echo 10 > /sys/module/zfs/parameters/zfs_txg_timeout`

Permanent:
* TBD

#### Interessting parameters

* zfs_txg_timeout
    * Flush dirty data to disk at least every N seconds (maximum txg duration)
    * Default value: 5.

## Limitations
I is not yet possible to import, migrate or export a VDI to/from a ZFS SR.