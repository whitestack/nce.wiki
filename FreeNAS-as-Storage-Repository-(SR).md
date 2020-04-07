# NFS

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