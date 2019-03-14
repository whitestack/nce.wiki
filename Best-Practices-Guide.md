# RAM Size of Dom0

* up to 64GB Host RAM -> assign at least 4GB RAM for Dom0
* 128GB or more Host RAM -> assign at least 8GB RAM for Dom0

Note: If you use ZFS, at least 16GB Dom0 RAM are recommended to avoid swapping. ZFS (in standard configuration) uses half the RAM as cache!

# Creating SRs
* Create THIN-sr (dafault ext3)

`xe sr-create host-uuid=46e3dd3c-8c47-4d16-9d2e-1912e04236ed content-type=user name-label="storage-label" shared=false device-config:device=/dev/sdX type=ext`
# Define Suspend-SR
`xe host-list`
`xe pool-list`
and then:
`xe pool-param-set suspend-image-SR=<SR UUID> uuid=<POOL UUID>`

# Networking
# Working with VMs - command line
# Backup
# Debugging