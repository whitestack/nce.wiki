!!! Warning - Experimental kernels are not fully tested, hence can break or may not receive future updates !!!

You can report issues [here](https://github.com/xcp-ng-rpms/kernel-4.9/issues).

## Kernel-exp (4.9) is an experimental kernel made available for XCP-NG dom0 system. With this kernel a bunch of [new features](https://kernelnewbies.org/Linux_4.9) can be available. 

Some notables are
* copy-on-write support on XFS
* BBR TCP congestion control algorithm (improved network throughput)
* EXT4 - Allow parallel DIO reads
* NFS - Implement the COPY call
* Recent rbd & libceph
* General fixes and performance improvements

## To install the kernel-exp in XCP-NG Host
```
yum install kernel-exp --enablerepo=xcp-ng-extras_testing
yum swap blktap blktap-kernel4.9 --enablerepo=xcp-ng-extras_testing
```

### Create grub entry at 0
```
menuentry 'XCP-ng 4.9' {
        search --label --set root root-kbonvw
        multiboot2 /boot/xen.gz dom0_mem=752M,max:752M watchdog ucode=scan dom0_max_vcpus=4 crashkernel=192M,below=4G console=vga vga=mode-0x0311
        module2 /boot/vmlinuz-4.9-xen root=LABEL=root-kbonvw ro nolvm hpet=disable xencons=hvc console=hvc0 console=tty0 quiet vga=785 splash plymouth.ignore-serial-consoles
        module2 /boot/initrd-4.9-xen.img
}
```

### Reboot


***


## To uninstall/disable the kernel-exp in XCP-NG Host
### Update grub file to remove menu entry
```
menuentry 'XCP-ng 4.9' {
        search --label --set root root-kbonvw
        multiboot2 /boot/xen.gz dom0_mem=752M,max:752M watchdog ucode=scan dom0_max_vcpus=4 crashkernel=192M,below=4G console=vga vga=mode-0x0311
        module2 /boot/vmlinuz-4.9-xen root=LABEL=root-kbonvw ro nolvm hpet=disable xencons=hvc console=hvc0 console=tty0 quiet vga=785 splash plymouth.ignore-serial-consoles
        module2 /boot/initrd-4.9-xen.img
}
```

### Reboot

```
yum remove kernel-exp
yum swap blktap-kernel4.9 blktap
```

### Reboot