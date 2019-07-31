# Hyperv:
* Remove Hyperv tools from every VM if installed.
* Install NFS Server on a Windows Server.
* Create an NFS share on that server.
* Mount NFS share as a Storage Repository in XenCenter.
* Copy the VHD file you want to Import to the Windows/NFS share.
*  Create a new VM in xcp-ng with no disks.
*  Attach the VHD from the NFS share to your new VM.
*  Install Xenserver Tools.  