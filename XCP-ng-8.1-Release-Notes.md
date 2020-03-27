TODO: write release notes. Until then, see this forum thread https://xcp-ng.org/forum/post/23301

## Migrate from experimental EXT4 Storage Repositories

Our former experimental `ext4` storage driver is deprecated, because the official `ext` storage driver now defaults to ext4 for new storage repositories. XCP-ng 8.1 still has support for the experimental `ext4` driver for existing storage repositories, but:
* In a future release, that driver will be removed and associated SRs will not work anymore.
* In XCP-ng 8.1, the driver will refuse to create new `ext4` storage repositories.

It is highly recommended to convert any existing storage repository that uses the `ext4` experimental storage driver. This is done by moving the VMs out of the SR, destroying it and recreating it with the `ext` type.

See "Destroy and re-create a local SR" below.

## Convert an existing EXT3 storage repository to EXT4

The safest option to convert an EXT3 local storage repository to EXT4 is to move the VMs out, destroy the SR and re-create it on XCP-ng 8.1 with the `ext` type.

See "Destroy and re-create a local SR" below.

## Destroy and re-create a local SR

* Upgrade the pool to XCP-ng 8.1
* Then for each host with a local storage that needs being re-created, starting with the pool master:
  * If the local SR to be destroyed is using the experimental `ext4` driver, install the `sm-additional-drivers` package on the host and restart the toolstack: `yum install sm-additional-drivers -y && xe-toolstack-restart`.
  * Back-up your VMs.
  * Move the VMs from that local SR towards another SR, or export them then delete them (Note: an export will not retain the snapshots).
  * Check that the SR is now empty.
  * Note the *SR uuid* (visible in Xen Orchestra, or in the output of `xe sr-list`).
  * Find the associated PBD: `xe pbd-list sr-uuid={SR-UUID}`
    * Note the *PBD uuid*.
    * Note the associated device (e.g. `/dev/sdb`).
  * Unplug the PBD: `xe pbd-unplug uuid={PBD-UUID}`
  * Destroy the SR: `xe sr-destroy uuid={SR-UUID}`
  * Create the new SR:
    * `xe sr-create type=ext name-label="Local EXT storage" host-uuid={HOST-UUID} device-config:device={DEVICE}`
    * Example: `xe sr-create type=ext name-label="Local EXT storage" host-uuid=c9800783-5202-4ccb-87fd-ff8ced6c935f device-config:device=/dev/sdb`
* When you have handled all the servers of the pool, then for each host, if you had installed the `sm-additional-drivers` package, remove it (unless you also have XFS SRs): `yum remove sm-additional-drivers xfsprogs`.
