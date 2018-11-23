1. Find your devices ID on the PCI-bus using `lspci` on CLI

```
[root@xen ~]# lspci
[...]
04:01.0 Ethernet controller: Intel Corporation 82541PI Gigabit Ethernet Controller (rev 05)
```

2. Tell XCP-ng's Dom0 not to use this device for Dom0: add `xen-pciback.hide=(04:01.0)` to the first `module2` on the first boot entry in `/boot/grub/grub.cfg`

_Before_
```
module2 /boot/vmlinuz-4.4-xen [...] plymouth.ignore-serial-consoles
```
_After_
```
module2 /boot/vmlinuz-4.4-xen [...] plymouth.ignore-serial-consoles xen-pciback.hide=(04:01.0)
```

3. Reboot the XCP-ng host

4. Check with `xl pci-assignable-list` on CLI

```
[root@xen ~]# xl pci-assignable-list
0000:04:01.0
```

5. Put this PCI device 'into' your VM

```
xe vm-param-set other-config:pci=0/0000:04:01.0 uuid=<vm uuid>
```

6. Start your VM and be happy :-)