# How to install our experimental alternate kernel package: kernel-exp (4.9) or kernel-alt (4.19)

> **Warning - Experimental kernels are not fully tested, hence can break or may not receive future updates.**

You can report issues [here](https://github.com/xcp-ng/xcp/issues).

# In XCP-ng 8.1

The package is named as `kernel-alt` ("alternate" or "another long term" kernel) for XCP-NG 8.

It is kernel 4.19, as the main kernel, but with all updates from the linux 4.19 branch applied.

## Installation
You can install it using

```
yum install kernel-alt --enablerepo=xcp-ng-testing
```

### Boot
Create grub entry at 0 (`/boot/grub/grub.cfg`) and adapt the values to your system:

```
menuentry 'XCP-ng alt' {
        search --label --set root root-bdtixc
        multiboot2 /boot/xen.gz com1=115200,8n1 dom0_mem=1232M,max:1232M watchdog ucode=scan dom0_max_vcpus=1-4 crashkernel=256M,below=4G console=com1,vga vga=mode-0x0311 nmi=ignore
        module2 /boot/vmlinuz-4.19.102-xen root=LABEL=root-bdtixc ro nolvm hpet=disable xencons=hvc console=hvc0 console=tty0 vga=785 plymouth.ignore-serial-consoles nmi=ignore
        module2 /boot/initrd-4.19.102-xen.img
}
```

Pay special attention to "--set root **root-bdtixc**" and "root=LABEL=**root-bdtixc**" to match it with your root label.

Reboot and you are set!

## Uninstall

Remove the grub entry:

```
menuentry 'XCP-ng alt' {
        search --label --set root root-bdtixc
        multiboot2 /boot/xen.gz com1=115200,8n1 dom0_mem=1232M,max:1232M watchdog ucode=scan dom0_max_vcpus=1-4 crashkernel=256M,below=4G console=com1,vga vga=mode-0x0311 nmi=ignore
        module2 /boot/vmlinuz-4.19.102-xen root=LABEL=root-bdtixc ro nolvm hpet=disable xencons=hvc console=hvc0 console=tty0 vga=785 plymouth.ignore-serial-consoles nmi=ignore
        module2 /boot/initrd-4.19.102-xen.img
}
```

Then reboot. If you want to remove it completely:

```
yum remove kernel-alt
```

# In XCP-ng 8.0

The package is named as `kernel-alt` ("alternate" or "another long term" kernel) for XCP-NG 8.

It is kernel 4.19, as the main kernel, but with all updates from the linux 4.19 branch applied.

## Installation
You can install it using

```
yum install kernel-alt --enablerepo=xcp-ng-testing
```

### Boot
Create grub entry at 0 (`/boot/grub/grub.cfg`) and adapt the values to your system:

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

## Uninstall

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

# In XCP-ng 7.6

## Kernel-exp (4.9)

It's an experimental kernel made available for XCP-NG dom0 system 7.6. Current version is based on mainline 4.9.156 and applicable XS patches. With this kernel a bunch of [new features](https://kernelnewbies.org/Linux_4.9) can be available.

Some of them are:

* copy-on-write support on XFS
* BBR TCP congestion control algorithm (improved network throughput)
* EXT4 - Allow parallel DIO reads
* NFS - Implement the COPY call (NFS Client 4.2)
* Recent rbd & libceph
* Enabled write support for NTFS
* General fixes and performance improvements


## Installation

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

## Uninstall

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