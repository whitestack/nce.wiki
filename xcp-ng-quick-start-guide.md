Hi,

this is a guide to quick install and pepare XCP-ng for a production environement.

In this example we will be using thin (ext3) local storage. Later on I'll provide more information about using SAN-storage.

1. Install XCP-ng from available iso image
2. During install unselect all available storage options. I've discovered a bug in xenserver setup - even if You select the option to create thin storage during xcp-ng or xenserver setup it will not work (Note from borzel: where is the link to that?)

# Creating SRs
* Create THIN-sr (default ext3)
    * list avaiable storage devices: `lsblk`
    * identify the disk where your SR will be, for example: /dev/sda

run command:
`xe sr-create host-uuid=UUID_OF_YOUR_HOST content-type=user name-label="storage-label" shared=false device-config:device=/dev/sda type=ext`

it will take some time to create the SR. Creating 16TB raid10 SR takes about 20 minutes.

# Define Suspend-SR
* `xe host-list`
* `xe pool-list`

and then:

* `xe pool-param-set suspend-image-SR=<SR UUID> uuid=<POOL UUID>`

# Networking
# installing XOA
* update hosts
# Working with VMs - command line
# Backup
# Debugging