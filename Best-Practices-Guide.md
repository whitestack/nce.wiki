# RAM Size of Dom0 / Control Domain

##### Hint: `Dom0` or `Control Domain` means the same.

_At least set 2GB RAM for Dom0. Below that your XCP-ng may experience performance issues or other weird errors._

In general it depends on the amount of VM's and their workload.

* up to 64GB Host RAM -> 4GB RAM for Dom0
* 128GB or more Host RAM -> 8GB RAM for Dom0

Note: If you use ZFS, assign at least 16GB RAM to avoid swapping. ZFS (in standard configuration) uses half the Dom0 RAM as cache!

# Should I build a pool or use separate hosts?

Build a pool:
* If you want to live migrate VMs without copying the virtual disks.
* If you want to group a large amount of hosts together.
* **You need**
    * Hosts with the same amount of network cards, the network setup has to be the same on all pool members.
* **You should use**
    * Shared Storage (NFS, iSCSI or some other sort of non-local storage)
    * Same or feature compatible CPU's. The pool uses only the CPU features that are present on all CPU's for live migration purposes. If you have a very old CPU in one of the pool members, all the other pool members will only use it's reduced featureset.


