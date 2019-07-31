TODO: list the features of XCP-ng as complete virtualization solution.

## ZFS support
Features:
* Pooled storage
* Copy-on-write
* Snapshots
* Data integrity verification and automatic repair
* RAID-Z
* Maximum 16 Exabyte file size
* Maximum 256 Quadrillion Zettabytes storage

## UEFI support for guests
This feature is still experimental, use with caution

## Xen Orchestra quick deploy

It's now possible to deploy Xen Orchestra directly from the host welcome page in a very easy way. 

## Software RAID support
Software RAID is now supported during XCP-ng install. Behind the scenes, it uses mdadm, which is the default software RAID system in Linux. It's well supported and very mature. We only exposed RAID1, because for a root partition, this is the most widespread use case. And the safest one too!

Enabling RAID is pretty easy, when you select the disk to install the XCP-ng system, click on the "Software RAID" button:
![](https://xcp-ng.org/wp-content/uploads/2018/09/raid1_1.png)

## Net install ISO
We are also providing a Net Install ISO: it's only 100MiB!

The only visible difference using the installer: you won't have a "local source" (ISO) to download the package, but 2 choices:
![](https://xcp-ng.org/wp-content/uploads/2018/09/netinstall1.png)
If you select HTTP, we already pre-filled the option with the URL of our repo so you just have to click on "Ok":