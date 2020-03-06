We provide an alternate kernel on XCP-ng 8.0 and above, named `kernel-alt`. It is kernel 4.19, as the main kernel, but with all updates from the linux 4.19 branch applied. By construction, it should thus be stable. However it **receives less testing** so we cannot fully guarantee against regressions (any detected regression we'd work on a fix quickly, of course). We also backport security fixes from the main kernel to the alternate kernel when needed.

This kernel is mainly targeted at:
* Testing whether kernel.org fixes improve situations where the main kernel and drivers have issues on specific hardware.
* Allowing a system to work temporarily when the main kernel has an issue regarding your specific hardware, until we can fix the main kernel. **For this to happen, you need to tell us if you are in a situation where the main kernel doesn't work whereas the alternate kernel does!**

Report issues [here](https://github.com/xcp-ng/xcp/issues).

## In XCP-ng 8.1

### During system installation
* In BIOS mode, press F2 at early boot stage when offered the choice then type `install-alt`.
* In UEFI mode, select the boot option mentioning the alternate kernel from the grub menu.

This will boot the installer with the alternate kernel and also install the alternate kernel on the system in addition to the main one (but will not make the alternate kernel the default boot option for the installed system).

### Installation on an existing system
You can install it using

```
yum install kernel-alt
```

This will install the kernel and add a grub boot menu entry to boot from it. It will **not** default to it unless you change the default in `grub.cfg` (/boot/grub/grub.cfg` or `/boot/efi/EFI/xenserver/grub.cfg` depending on whether you are in BIOS mode or UEFI mode).

There may also be a newer release of kernel-alt in testing:

```
yum install kernel-alt --enablerepo=xcp-ng-testing
```

### Uninstall
Boot the main kernel, then:
```
yum remove kernel-alt
```

This will remove the added grub entry automatically too and set default boot to main kernel if needed.


## In XCP-ng 8.0

Things are a bit more manual.

### Install

```
yum install kernel-alt --enablerepo=xcp-ng-testing
```

### Configure boot
Create grub entry at 0 (`/boot/grub/grub.cfg` or `/boot/efi/EFI/xenserver/grub.cfg`) and adapt the values to your system:

```
menuentry 'XCP-ng alt' {
        search --label --set root root-bdtixc
        multiboot2 /boot/xen.gz com1=115200,8n1 dom0_mem=1232M,max:1232M watchdog ucode=scan dom0_max_vcpus=1-4 crashkernel=256M,below=4G console=com1,vga vga=mode-0x0311 nmi=ignore
        module2 /boot/vmlinuz-4.19.68-xen root=LABEL=root-bdtixc ro nolvm hpet=disable xencons=hvc console=hvc0 console=tty0 vga=785 plymouth.ignore-serial-consoles nmi=ignore
        module2 /boot/initrd-4.19.68-xen.img
}
```

Pay special attention to "--set root **root-bdtixc**" and "root=LABEL=**root-bdtixc**" to match it with your root label.

Reboot and you are set!

### Uninstall

Remove the grub entry:

```
menuentry 'XCP-ng alt' {
        search --label --set root root-bdtixc
        multiboot2 /boot/xen.gz com1=115200,8n1 dom0_mem=1232M,max:1232M watchdog ucode=scan dom0_max_vcpus=1-4 crashkernel=256M,below=4G console=com1,vga vga=mode-0x0311 nmi=ignore
        module2 /boot/vmlinuz-4.19.68-xen root=LABEL=root-bdtixc ro nolvm hpet=disable xencons=hvc console=hvc0 console=tty0 vga=785 plymouth.ignore-serial-consoles nmi=ignore
        module2 /boot/initrd-4.19.68-xen.img
}
```

Then reboot. If you want to remove it completely:

```
yum remove kernel-alt
```


## In XCP-ng 7.6

XCP-ng 7.6 did not have the alternate kernel 8.x has, but had an experimental 4.9 kernel.

### Kernel-exp (4.9)

It's an experimental kernel made available for XCP-NG dom0 system 7.6. Current version is based on mainline 4.9.156 and applicable XS patches. With this kernel a bunch of [new features](https://kernelnewbies.org/Linux_4.9) can be available.

Some of them are:

* copy-on-write support on XFS
* BBR TCP congestion control algorithm (improved network throughput)
* EXT4 - Allow parallel DIO reads
* NFS - Implement the COPY call (NFS Client 4.2)
* Recent rbd & libceph
* Enabled write support for NTFS
* General fixes and performance improvements


### Installation

Note that although it is possible to have several kernels on the same system, only one will work at a given time, because the `blktap` package is tighly linked to the kernel version.

```
yum install kernel-exp --enablerepo=xcp-ng-extras_testing
yum swap blktap blktap-kernel4.9 --enablerepo=xcp-ng-extras_testing
```

### Boot

Create grub entry at 0 (`/boot/grub/grub.cfg`) and adapt the values to your system:

```
menuentry 'XCP-ng 4.9' {
        search --label --set root root-kbonvw
        multiboot2 /boot/xen.gz dom0_mem=752M,max:752M watchdog ucode=scan dom0_max_vcpus=4 crashkernel=192M,below=4G console=vga vga=mode-0x0311
        module2 /boot/vmlinuz-4.9-xen root=LABEL=root-kbonvw ro nolvm hpet=disable xencons=hvc console=hvc0 console=tty0 quiet vga=785 splash plymouth.ignore-serial-consoles
        module2 /boot/initrd-4.9-xen.img
}
```
Pay special attention to "--set root **root-kbonvw**" and "root=LABEL=**root-kbonvw**" to match it with your root label.

Reboot and you are set!

### Uninstall

Remove the grub entry:

```
menuentry 'XCP-ng 4.9' {
        search --label --set root root-kbonvw
        multiboot2 /boot/xen.gz dom0_mem=752M,max:752M watchdog ucode=scan dom0_max_vcpus=4 crashkernel=192M,below=4G console=vga vga=mode-0x0311
        module2 /boot/vmlinuz-4.9-xen root=LABEL=root-kbonvw ro nolvm hpet=disable xencons=hvc console=hvc0 console=tty0 quiet vga=785 splash plymouth.ignore-serial-consoles
        module2 /boot/initrd-4.9-xen.img
}
```

Restore the original `blktap`
```
yum swap blktap-kernel4.9 blktap
```

Then reboot. If you want to remove it completely:

```
yum remove kernel-exp
```