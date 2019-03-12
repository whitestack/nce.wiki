In XCP-ng, there is only one version of the kernel that is supported at a given time, and possible experimental [[alternate kernels|Alternate kernel]] provided. The policy differs whether the kernel modules are for XCP-ng's supported kernel or for an .

# Policy relative to kernel modules of the main supported kernel

## Supported modules vs optional modules

A base installation of XCP-ng comes with:
* a linux kernel (the `kernel` RPM), including lots of drivers,
* several kernel modules packaged as separate RPMs (example: `broadcom-bnxt-en` for the `bnxt_en` kernel module). Most of those are drivers for hardware devices. Those RPMs either provide drivers that are not included in the base kernel, or updated versions. They are pulled as dependencies of the `vendor-drivers` RPM. Those packages that are installed by default will be designated as **supported modules** in what follows, as opposed to **optional modules**.

Through our update and installation RPM repositories, we also provide additional optional modules for the supported kernel version, to be installed by the user directly using `yum install`:
  * **alternative versions** of the officially supported drivers. Their name is usually the same as the package they override, with an added `-alt` suffix (example: `broadcom-bnxt-en-alt`). Alternative versions can be installed for better support of recent hardware or in the hope that bugs in the base drivers have been fixed in newer versions. They won't remove the supported drivers, but the kernel will load the alternative ones instead.
  * additional modules for **extra features** (can be experimental). Example: `kmod-zfs-4.4.0+10` for ZFS support in the `4.4.0+10` kernel.

## Module Updates

This section discusses the kind of updates kernel modules can receive during the maintenance cycle of a given release of XCP-ng (e.g. XCP-ng 7.6). For information about the update process, see [[Updates Howto]].

Updates for *supported modules* are offered automatically when one updates their host. In order to avoid risks of regression, they are usually only updated if there's an important bug to fix, or a security issue with them.

Updates for *optional modules* are offered only if the given optional modules are installed on the host. We may update to a newer version of the modules at any time.

## Naming of the RPMs

We'll now discuss naming conventions for packages that provide kernel modules. This is mostly targeted at packagers, but can also be useful to users who wish to understand the naming schemes.

### Vendor drivers

**Supported modules**

Inherited from XenServer, the naming convention is `{vendor}-{module-name}`. Example: `bnxt_en.ko` => `broadcom-bnxt-en`. Note that underscore character in the `bnxt_en.ko` driver gets replaced by a dash in the RPM name: `bnxt-en`. And `.ko` is omitted. Another accepted scheme if unambiguous, also inherited from XenServer, is `{vendor}-{device-name}`, for example `qlogic-netxtreme2`.

**Alternative versions (optional modules)**

The convention is the same, with a `-alt` suffix: `{vendor}-{module-name}-alt`. Example: `broadcom-bnxt-en-alt`.

### Other modules

Kernel modules that are not directly related to devices from a given vendor escape the above convention and should instead by named: `{module-name}-module`. Example: `ceph.ko` => `ceph-module`.

### Exceptions

When we import third party RPMs that build kernel modules, we may choose to keep the original name in order to minimize spec file changes. Examples that fall in that category: `kmod-zfs-{kernel_version}` and `kmod-spl-{kernel_version}`. Their name depends on the version of the kernel. In XCP-ng 7.6, they are named `kmod-zfs-4.4.0+10` and `kmod-spl-4.4.0+10`.

## Versioning of the RPMs

Since we only support one version of the kernel, we don't need to include the kernel version in the package name in addition to the module version. So the `Version` tag of the RPM is that of the module.

Example: `broadcom-bnxt-en-alt-1.9.2-3.xcpng.x86_64.rpm` is the `bnxt_en` module in version 1.9.2.

Exceptions: the abovementioned `kmod`-packages such as `kmod-zfs-4.4.0+10-0.7.11-1.el7.centos.x86_64.rpm` (includes the kernel version in the name, and the module version is 0.7.11).

## Where the modules are installed on the system

Intended mostly for packagers, this section can also be useful to users.

Kernel modules can be present in several places. In XCP-ng, we use the following:
* built-in modules are in 
* modules packaged as separate RPMs are installed in `/lib/modules/{kernel_version}/updates` (inherited from XenServer). This is quite a standard way to override the built-in modules.
* alternative optional versions of the default modules are installed in `/lib/modules/{kernel_version}/override`. This is not standard, so we alter the configuration of `depmod` to give the priority to modules in this directory. See "`depmod` configuration for alternative modules" below.

We can have up to three versions of the same module on the system, one from the kernel, one from XCP-ng's set of supported modules, and one alternative modules that overrides both:
```
/usr/lib/modules/4.4.0+10/kernel/drivers/net/ethernet/broadcom/bnxt/bnxt_en.ko
/usr/lib/modules/4.4.0+10/updates/bnxt_en.ko
/usr/lib/modules/4.4.0+10/override/bnxt_en.ko
```

### `depmod` configuration for alternative modules

TODO:
* per-package override in XCP-ng 7.6
* system-wide override in XCP-ng 8.0 and above

## How to use alternative modules

TODO:
* how to find them
* how to install
* how to load without rebooting (but advised to reboot to make sure they are correctly loaded at boot) 
* how to check that they are being used (modinfo, depmod -an, kernel messages)
* how to go back to a lower alternative version and how to prevent them from being updated (with caution, can cause an upgrade issue)
* how to go back to the main supported driver