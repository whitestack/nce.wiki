# VMware / VirtualBox:  
Importing a VMware linux VM, you may encounter an error similar to this on boot:  

`dracut-initqueue[227]: Warning: /dev/mapper/ol-root does not exist`  

The fix for this is installing some xen drivers *before* exporting the VM from VMware:  

`dracut --add-drivers "xen-blkfront xen-netfront" --force`

[See here](https://unix.stackexchange.com/questions/278385/boot-problem-in-linux/496037#496037) for more details. Once the imported VM is properly booted, remove any VMware related tooling and be sure to install [https://github.com/xcp-ng/xcp/wiki/Guest-Tools](Xen guest tools.)


# HyperV:
* Remove HyperV tools from every VM if installed.
* Install an NFS Server somewhere.
* Create an NFS share on that server.
* Mount the NFS share as a Storage Repository in XenCenter or XOA.
* Copy the VHD file you want to import to the NFS share.
* Create a new VM in xcp-ng with no disks.
* Attach the VHD from the NFS share to your new VM.
* Install Xenserver Tools.  