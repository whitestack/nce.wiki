The XCP-ng host must be a 64-bit x86 server-class machine devoted to hosting VMs. XCP-ng creates an optimized and hardened Linux partition with a Xen-enabled kernel. This kernel controls the interaction between the virtualized devices seen by VMs and the physical hardware.

XCP-ng can use:

* Up to 5 TB of RAM
* Up to 16 physical NICs
* Up to 288 logical processors per host.

## CPUs

One or more 64-bit x86 CPUs, 1.5 GHz minimum, 2 GHz or faster multicore CPU recommended.

To support VMs running Windows or more recent versions of Linux, you require an Intel VT or AMD-V 64-bit x86-based system with one or more CPUs.

> Note: To run Windows VMs or more recent versions of Linux, enable hardware support for virtualization on the XCP-ng host. Virtualization support is an option in the BIOS. It is possible that your BIOS might have virtualization support disabled. For more information, see your BIOS documentation.

To support VMs running supported paravirtualized Linux, you require a standard 64-bit x86-based system with one or more CPUs.

## Memory (RAM)

2 GB minimum, 4 GB or more recommended

## Disk

* Locally attached storage (PATA, SATA, SCSI) with 46 GB of disk space minimum, 70 GB of disk space recommended
* SAN via HBA (not through software) when installing with multipath boot from SAN.

## Network

100 Mbit/s or faster NIC. One or more Gb, or 10 Gb NICs is recommended for faster P2V and export/import data transfers and VM live migration.

XCP-ng requires an IPv4 network for management and storage traffic.

## Misc

* Ensure that the time setting in the BIOS of your server is set to the current time in UTC.

* Ensure that that server power plan isn't configured to use a BIOS-managed profile. Depending on the workload, it may cause a big performance penalty due to aggressive down clock and higher latencies in frequency scaling. If power consumption and heat are concerns, set "OS/Hypervisor-managed". For maximum performance (and no energy savings), set "Performance". The profile names vary from server vendors.

* In some support cases, serial console access is required for debug purposes. When setting up the XCP-ng configuration, we recommend that you configure serial console access. For hosts that do not have physical serial port or where suitable physical infrastructure is not available, investigate whether you can configure an embedded management device. For example, Dell DRAC or HP iLO.

