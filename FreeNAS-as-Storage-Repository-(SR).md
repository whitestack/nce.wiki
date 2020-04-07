# NFS

## Basic Setup

Below the steps to follow to create an NFS storage repository in FreeNAS that you can use for XCP-ng.

_Note: this documentation is based on a FreeNAS-11.3-U1_

**1. Create a dataset**

In Storage > Pools > Add Dataset (... Button)

**2. Set permissions**

Once the dataset is created, go to Edit Permissions and give Write Access to Group & Other which will be off by default
You won't need to Apply Permissions Recursively if this is a new and empty storage, else, you might have to.

**3. Enable NFS**

Sharing > Unix Shares (NFS) > Add
* Browse for the Path
* Set a description
* Check the **All dirs** option

This is the bare minimum, you can go ahead and save now or continue with the 4. Step

**4. Security**

By going to Advanced Mode, you can set the Authorized Networks and/or Authorized Hosts and IP addresses to limit the access to the NFS shared to your XCP-ng hosts only.

This is certainly recommanded as this mount should not be used by anything outside the XCP-ng scope.

## Troubleshooting

Below errors encountered with a FreeNAS Setup:

`SR_BACKEND_FAILURE_88(, NFS SR creation error [opterr=remote directory creation error is 13], )`

This indicates access to the NFS was OK, but the permissions didn't allow XCP-ng to create the SR folder (<uuid>). Check point 2 above for the fix

`SR_BACKEND_FAILURE_73(, NFS mount error [opterr=mount failed with return code 32], )`

In one case at least, this was related to the **All dirs** option not being set the creation of the SR will succeed, but since the hosts will try to mount the subdirectory on the NFS share, this option is required.