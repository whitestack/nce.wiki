The "best practices" below are contributed by XCP-ng's community. If you think that some need to be refined or corrected, please open a thread about it on the forum and/or add your point of view in this page until a consensus is reached.

# RAM Size of Dom0 / Control Domain

**Hint: `Dom0` or `Control Domain` means the same.**

Issues can arise when the control domain is lacking memory, that's why we advise to be generous with it whenever possible. Default values from the installer may be too low for your setup. In general it depends on the amount of VM's and their workload. If constraints do not allow you to follow the advice below, you can try to set lower values.

In any case:
* monitor RAM usage in the control domain
* if issues arise (failed live migration for example), [[look at the logs|Logfiles]] for messages related to lack of memory

#### Advised values

* we advise to give at least 2GB of RAM for Dom0. Below that your XCP-ng may experience performance issues or other weird errors.
* up to 64GB Host RAM -> 4GB RAM for Dom0
* 128GB or more Host RAM -> 8GB RAM for Dom0

Note: If you use ZFS, assign at least 16GB RAM to avoid swapping. ZFS (in standard configuration) uses half the Dom0 RAM as cache!

#### How to check the current amount of RAM and its usage

`top` or `free -m`

#### How to change the RAM settings

Example with 4 GiB:
`/opt/xensource/libexec/xen-cmdline --set-xen dom0_mem=4096M,max:4096M`

Do not mess the units and make sure to set the same value as base value and as max value.

Reboot to apply.

# Should I build a pool or use separate hosts?

Build a pool:
* If you want to live migrate VMs without copying the virtual disks. (Shared storage is mandatory!)
* If you want to group a large amount of hosts together.
* **You need**
    * Hosts with the same amount of network cards, the network setup has to be the same on all pool members.
* **You should use**
    * Shared Storage (NFS, iSCSI or some other sort of non-local storage)
    * Same or feature compatible CPU's: Pools need to be vendor homogeneous - Intel OR AMD, mixing is not possible due to partly different instruction sets)
The pool uses only the CPU features that are present on all CPU's for live migration purposes. If you have a very old CPU in one of the pool members, all the other pool members will only use it's reduced featureset.

# HVM or PV?

* **Hardware Virtual Machine (HVM)**

Hardware-assisted virtual machine (HVM) is a Xen specific phrase to describe a platform virtualization approach that enables full virtualization. Full virtualization is used to simulate a hardware environment or virtual machine where a guest server executes instructions in complete isolation. Each guest server is unaware of and runs independently of the other guest servers on the physical machine. This means each guest server can run on its own OS, so you can have one guest running on Linux and another one on Windows. The Guest OS will require no modification to run on the Host OS.

In the past, speed to network and storage had lower performance since the hardware access was being emulated. The case is no longer true and HVM is equal, if not better than PV.

HVM requires a CPU which supports virtualization, either Intel VT-x or AMD-V.

* **Paravirtualization (PV)**

With paravirtualization (PV), the guest servers are aware of the hypervisor and their guest status. 
The Guest OS requires modifications to run properly. The modifications are meant to allow hardware access at near native speed as if the Guest were the Host OS.
Each Linux kernel used in PV are specifically designed to be used for PV. The kernel is not a typical kernel but modified.

PV does not require the use of a CPU which supports virtualization. The OS itself must support PV.

Other differences exist, but these are the main ones.

TODO
