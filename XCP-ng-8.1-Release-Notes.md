### Release information
* Released on 2020-03-31.
* Based on Citrix Hypervisor 8.1. Read [its release notes](https://docs.citrix.com/en-us/citrix-hypervisor/whats-new.html). 
* Base version of CentOS in dom0: 7.5
* [Xen 4.13](https://wiki.xenproject.org/wiki/Xen_Project_4.13_Feature_List).
* Kernel 4.19, with patches. Latest kernel hotfix from CH 8.1 at the date of release included in the release.

### What changed from XCP-ng 8.0
* UEFI support for guests is not experimental anymore
* Support for Secure Boot is *NOT INCLUDED* because it relies on Proprietary packages. We'll be raising the issue with the Xen community to see how to provide a FOSS implementation.
* Citrix announces:
  *  "Improved performance for VM imports and exports that use the XVA format" thanks to the use of a very efficient hash algorithm. Tests made with a 20G VM did not show any difference. According to the announcement the bigger the VM, the bigger the gains.
  * "Storage performance improvements"
  * "New Windows I/O drivers with improved performance"
  * (From https://bugs.xenserver.org/browse/XSO-951) The next update (apparently not published yet as of 2020-01-27) of the Windows Drivers through Windows Update should at last be compatible with non-english locales! 
* `chrony` replaces `ntp` for time synchronisation
* Support for PV guests is now deprecated
  * templates for creating PV guests have been removed
  * existing guests will still run
  * it is advised to convert them to HVM guests
  * a compatibility layer should be provided in the future for PV guests that really can't be converted. But really anyone who can convert to HVM, should
  * due to how 32-bit PV guests work, keeping it functioning on newer hardware with newer features comes with an increasing performance cost, and the linux kernel is about to drop support for 32-bit PV guests
* Support for AMD EPYC 7xx2(P) added
* Dynamic Memory Control (DMC) is deprecated and will be removed in the future.
* VSS and quiesced snapshots support is removed, because it never worked correctly and caused more harm than good. Note that Windows guest tools version 9 (the default for recent versions of Windows if you install Citrix drivers) already removed VSS support, even for older versions of CH / XCP-ng
* **At the same time, we in XCP-ng and Xen Orchestra projects provide a new feature to replace the need for quiesced snapshots: [backups with RAM](https://xen-orchestra.com/blog/devblog-6-backup-ram/)**
* For new local storage repositories using the EXT filesystem, it now defaults to `ext4`. 
  * The transition from our experimental `ext4` storage driver is not automatic.
  * **Instructions for transitioning written in a specific section below.**
  * **`sm-additional-drivers` package updated to refuse to create new experimental `ext4` SRs since ext4 is already the default with the `ext` driver.**
* Status of our specific packages:
  * Experimental support for XFS in local storage repository still available through the `sm-additional-drivers` package.
  * ZFS still available as an additional package and **updated to 0.8.3**.
  * **[Alternate kernel]() now available, version 4.19.102 (probable update to 4.19.108 before final release). Installing it now automatically adds a new boot entry in grub's configuration, to make testing easier. Default entry remains that of the main kernel.**
  * **netdata RPMs are now ready**
    * **@r1 contributed a fix to netdata project to bring support for Xen 4.13**
    * **@stormi made netdata cache be RAM-only to workaround an upstream bug that could make the disk cache grow forever**
* **Plans are laid out for simpler installation and maintenance of Windows guest tools.** Unfortunately, we haven't found resources yet to implement them so the current state remains that of 8.0. ***If you're a developer on the Windows platforms, we're hiring! (full time or part time, contracts or hires) - Contact us.***
 * However we have updated the [documentation about the guest tools](https://github.com/xcp-ng/xcp/wiki/Guest-Tools), which is hopefully now clearer now!
* **Installer improvements**: see section below.
* **New leaf coalesce logic of VDIs with dynamic limits**: see section below.
* Fixed netxtreme drivers (`bnx2x` module) that crashed with some models
* Updated zstd to 1.4.4.

### Installer improvements in 8.1 RC

Our installer now offers two new installation options. In BIOS mode, access them with F2 when offered the choice. In UEFI mode, see the added boot menu entries.
* First new option: boot the installer with a 2G RAM limit instead of the 8G default. This is a workaround for installation issues on hardware with Ryzen CPUs. Though those are Desktop-class CPUs and not supported officially in the HCL, we tried to make it easier to workaround the infamous "installer crashes on Ryzen" issue.
* Second new option: boot the installer with our alternate kernel (kernel-alt). That kernel, built and maintained by @r1 for the team, is based on the main kernel, with all upstream kernel.org patches from the LTS 4.19 branch applied. It should be very stable by construction **but it receives less testing**. That option is there for cases when the main kernel and drivers have issues, so that you can quickly test if kernel.org patches have fixed it already. It will also install the alternate kernel in addition to the main kernel as a convenience. **If kernel-alt fixes issues for you, the most important thing to do is to tell us so that we may fix the main kernel!**

## New leaf coalesce logic with dynamic limits

We have backported patches from `sm`'s master branch, that implement a new, smarter, logic for leaf coalescing.

Those interested in the patches, see https://github.com/xcp-ng-rpms/sm/commit/ed1a55d727846cf5777c8258e6a8f3b068e8a35b (python code).

Feedback wanted.

## Documentation

Our main documentation is in our [wiki](https://github.com/xcp-ng/xcp/wiki) and you should also know that you can all take part in completing it. It's improving continuously and still has room for improvement. 

## How to upgrade from previous releases

Since XCP-ng 8.1.0 is a minor release, both upgrade methods are supported:
* From the installation ISO
* From command line using `yum` (from XCP-ng 8.0 only!)

Refer to the upgrade howto: https://github.com/xcp-ng/xcp/wiki/Upgrade-Howto

## How to upgrade from XCP-ng 8.1 beta or RC
Just use `yum update` or Xen Orchestra as if you were [installing updates to a stable release](https://github.com/xcp-ng/xcp/wiki/Updates-Howto).

## Announcement about our former experimental ext4 SR driver

It is now deprecated in 8.1. For a good reason: in XCP-ng 8.1 and above, following upstream changes, the ext driver now formats new SRs as EXT4. Existing SRs are untouched (so remain formatted as EXT3).

There is no easy way to convert an existing SR created with our driver, so those using it will need to move the VDIs out (to another SR or to export them), destroy the SR and create an EXT SR instead. Make sure to do this on XCP-ng 8.1. See instructions below.

The sm-additional-drivers package remains available in XCP-ng 8.1 in order to ease the transition. However We've broken the sr-create command on purpose. Any attempt to create a SR of type ext4 will result in an error with a message that explains that you need to use the ext type instead.

Our experimental driver will be completely removed in a later release, possibly XCP-ng 8.2.

### Migrate from experimental EXT4 Storage Repositories

Our former experimental `ext4` storage driver is deprecated, because the official `ext` storage driver now defaults to ext4 for new storage repositories. XCP-ng 8.1 still has support for the experimental `ext4` driver for existing storage repositories, but:
* In a future release, that driver will be removed and associated SRs will not work anymore.
* In XCP-ng 8.1, the driver will refuse to create new `ext4` storage repositories.

It is highly recommended to convert any existing storage repository that uses the `ext4` experimental storage driver. This is done by moving the VMs out of the SR, destroying it and recreating it with the `ext` type.

See "Destroy and re-create a local SR" below.

### Convert an existing EXT3 storage repository to EXT4

The safest option to convert an EXT3 local storage repository to EXT4 is to move the VMs out, destroy the SR and re-create it on XCP-ng 8.1 with the `ext` type.

See "Destroy and re-create a local SR" below.

### Destroy and re-create a local SR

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
