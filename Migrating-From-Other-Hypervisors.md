# HyperV:
* Remove HyperV tools from every VM if installed.
* Install an NFS Server somewhere.
* Create an NFS share on that server.
* Mount the NFS share as a Storage Repository in XenCenter or XOA.
* Copy the VHD file you want to import to the NFS share.
* Create a new VM in xcp-ng with no disks.
* Attach the VHD from the NFS share to your new VM.
* Install Xenserver Tools.  