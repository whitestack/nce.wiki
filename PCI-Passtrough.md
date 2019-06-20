## 1. Find your devices ID ([B/D/F](https://en.wikipedia.org/wiki/PCI_configuration_space#BDF)) on the PCI bus using one of the following methods:

**Method 1: List PCI Devices with `lspci`**

_This method is the easiest way to find devices._

```
[root@xen ~]# lspci
...
04:01.0 Ethernet controller: Intel Corporation 82541PI Gigabit Ethernet Controller (rev 05)
```

**Method 2: List System Device Classes with `find`**

_This method works best for finding the device ID by class. The example below the class is `net` and shows how to find the device ID of a specific network interface._

```
[root@xen ~]# find /sys/class/net -exec readlink {} +
../../devices/virtual/net/lo
../../devices/pci0000:00/0000:04:01.0/net/eth1
```

## 2. Tell XCP-ng not to use this device ID for Dom0

Add the **`xen-pciback.hide`** parameter to the first `module2` on the first boot entry in `/boot/grub/grub.cfg`

_Before_

`module2 /boot/vmlinuz-4.4-xen [...] plymouth.ignore-serial-consoles`

_After_

`module2 /boot/vmlinuz-4.4-xen [...] plymouth.ignore-serial-consoles`**`xen-pciback.hide=(04:01.0)`**

> You can hide multiple devices. If you wanted to add another device at `00:19.0` just append it to the parameter.
> 
> `module2 /boot/vmlinuz-4.4-xen [...] plymouth.ignore-serial-consoles`**`xen-pciback.hide=(04:01.0)(00:19.0)`**

## 3. Reboot the XCP-ng host

`[root@xen ~]# reboot`

## 4. Check with `xl pci-assignable-list` on CLI

```
[root@xen ~]# xl pci-assignable-list
0000:04:01.0
```

## 5. Put this PCI device 'into' your VM

`[root@xen ~]# xe vm-param-set`**`other-config:pci=0/0000:04:01.0`**`uuid=<vm uuid>`

> You can also passtrough multiple devices. If you wanted to passtrough another device at `00:19.0` just append it to the parameter.
> 
> `[root@xen ~]# xe vm-param-set`**`other-config:pci=0/0000:04:01.0,0/0000:00:19.0`**`uuid=<vm uuid>`

## 6. Start your VM and be happy :-)

`[root@xen ~]# xe vm-start uuid=<vm uuid>`