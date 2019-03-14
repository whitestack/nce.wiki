Hi
this is quide to quicky install and pepare xpn-ng for production environement

In this example we will be using Thin (ext3) local storage. Later on I'll provide info about using SAN-storage.

1. Install xcp-ng from avaiable iso image
2. During install diselect all available storage option. I've discovered a bug in xenserver setup - even if You select option to create thin storage during xcp-ng or xenserver setup it will not work

# Creating SRs
* Create THIN-sr (dafault ext3)
list avaiable storage devices:
lsblk
- identify disk where your SR will be eg. /dev/sda
run command:

`xe sr-create host-uuid=46e3dd3c-8c47-4d16-9d2e-1912e04236ed content-type=user name-label="storage-label" shared=false device-config:device=/dev/sdX type=ext`
- it will take some time to create sr. Creating 16TB raid10 SR takes about 20 minutes.
# Define Suspend-SR
`xe host-list`
`xe pool-list`
and then:
`xe pool-param-set suspend-image-SR=<SR UUID> uuid=<POOL UUID>`

# Networking
# installing XOA
* update hosts
# Working with VMs - command line
# Backup
# Debugging