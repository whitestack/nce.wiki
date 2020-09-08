For the full discussion about ZFS in XCP-ng, see this forum thread: https://xcp-ng.org/forum/topic/152/testing-zfs-with-xcp-ng

We introduced experimental ZFS support in XCP-ng 7.5. This page documents how to use it on XCP-ng 7.6.

This is experimental, use at your own risks!

* XCP-NG 8 much as been removed from setup.  Look at this first:  https://xcp-ng.org/forum/topic/1385/new-latest-zfs-version-in-xcp-ng-8-0/

## Limitations (only until XCP-ng 7.6 / ZoL v0.7) (XCP-ng 8.0 / ZoL v0.8 is good!)
* It is not yet possible to import, migrate or export a VDI to/from a ZFS SR.  But there is also a [Workaround of the Limitations](#workaround-of-the-limitations).
* Boot disk cannot be ZFS (but mdadm integrated into installer)
* XCP-ng Upgrade requires extra caution (see Known Issues)

## Known issues
### Metadata loss risk
The `file` SR type that we are currently using for ZFS is not able to detect cases when the directory is not mounted. As a consequence, when it finds an empty directory it removes all VDI from the XAPI database. When they come back at a later scan, they don't have any labels anymore nor knownledge about the VMs they are associated to. A dedicated SR driver for ZFS will be made available in XCP-ng 8.2 to avoid this:  https://github.com/xcp-ng/xcp/issues/401.

**Until you can transition to the new SR driver, this means that an upgrade done with XCP-ng's installer ISO will likely cause the metadata to be wiped after first reboot, because the `zfs` packages are not installed as part of the upgrade.**

A workaround is discussed here: https://xcp-ng.org/forum/post/31078

Updating using `yum` will retain the ZFS drivers and thus should avoid this issue, but you won't benefit from the system backup that the ISO upgrade does.

## ZFS Knowledge

* Wikipedia: https://en.wikipedia.org/wiki/ZFS
* OpenZFS Basics: https://www.youtube.com/watch?v=MsY-BafQgj4
* Blog full of useful information: http://www.zfsbuild.com

## Planning

Consider to assign more RAM to Dom0 because ZFS (in standard configuration) uses half the RAM as cache!
* How Much Ram:  This topic is debatable, but you should increase.  See here:  https://serverfault.com/questions/569354/freenas-do-i-need-1gb-per-tb-of-usable-storage-or-1gb-of-memory-per-tb-of-phys
* How to Change:  [[Best-Practices-Guide#ram-size-of-dom0--control-domain]]

## Installation
To make it work on XCP-ng 7.6, you need to modify `/etc/sparse_dd.conf`. Locate the following section:
```
# If true all writes will use O_DIRECT and bypass the Linux pagecache
# unbuffered = true
```
... and make it into...
```
# If true all writes will use O_DIRECT and bypass the Linux pagecache
unbuffered = false
```

Also install ZFS packages built for XCP-ng (In 8.0 there's no xcp-ng-extras. I think even in 7.6 you don't need it. Just install zfs from the default repositories with yum install.):
```
yum install --enablerepo="xcp-ng-extras" kmod-spl-4.4.0+10 kmod-zfs-4.4.0+10 spl zfs
```

Then run:

```depmod -a```

And

```modprobe zfs```

More info about how to test on https://xcp-ng.org/2018/08/03/xcp-ng-with-zfs/

## Setup

For documentation purposes we assume you want the four drives `/dev/sdb`, `/dev/sdc`, `/dev/sdd` and `/dev/sde` put into a RAID10 like ZFS pool called `tank`. But of course you can create the ZFS pool as you want (mirror, RAID-Z/Z2/Z3, single disk for testing, with SSD-caches... it's entirely up to you.)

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
Restore the original `sparse_dd.conf`.

## Updates
Run the above `yum install` commands again after every [[system update|Updates howto]] if they involve a kernel with a newer version number. It's also a good idea to regularly check what packages would `yum update --enablerepo='xcp-ng-extras'` update, then decide which ones you need.  (In 8.0 there's no xcp-ng-extras. I think even in 7.6 you don't need it. Just install zfs from the default repositories with yum install.)

## System upgrades
[[System upgrades|Upgrade Howto]] through the installation ISO image will not retain the changes made on the system.
[[System upgrades|Upgrade Howto]] using `yum` will retain them, but will create no backup.

## Workaround of the Limitations
As a workaround you can do a "stacked" setup with `ext4` ontop of a `ZVOL`. Here we show the creation of a file SR, because the EXT3 SR or EXT4 SR has an additional LVM-Layer between. But you could also use them as well :-)

1) Create ZVOL (use 128k sector size to get best performance!)

```
zfs create -b 128k -V 100G testpool/ext4-ontop-zfs
```

Hint: In default zfs creates ZVOLs with 8K sector size. This was intended for RAW use in database applications, but doesn't perform with a filesystem ontop. 

2) Format `ZVOL` with `ext4`
```
mkfs.ext4 /dev/zvol/testpool/ext4-ontop-zfs
```

3) Create the mountpoint
```
mkdir /srv/ext4-ontop-zfs
```

4) Mount it
```
mount /dev/zvol/testpool/ext4-ontop-zfs /srv/ext4-ontop-zfs
```

5) (optional) add the mount information to `/etc/fstab`
```
/dev/zvol/testpool/ext4-ontop-zfs /srv/ext4-ontop-zfs ext4 noatime,nodiratime 0 0
```

6) create a subfolder in the mounted ext4 filsystem (because the 'file' SR can not be created in the root of a filesystem)
```
mkdir /srv/ext4-ontop-zfs/SR
```

7) create the file SR
```
xe sr-create name-label=zfs-ext4 type=file shared=false device-config:location=/srv/zfs-ontop-ext4/SR host-uuid=XXXXXXXXXXXX
```

8.) Enjoy your supercool local ZFS storage!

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

#### Interesting parameters

* zfs_txg_timeout
    * Flush dirty data to disk at least every N seconds (maximum txg duration)
    * Default value: 5.
## To Document
* scrub script
* possible smart script