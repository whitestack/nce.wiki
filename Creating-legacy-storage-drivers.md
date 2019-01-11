A "legacy storage driver" is a driver for a new SR type, using the old storage stack (not `SMAPIv3`). We'll give you an example on how to do so for implementing an `ext4` driver, which doesn't existed in XenServer, and added in XCP-ng

## Write your Python driver

Legacy storage stack use Python files to work. Each file contains how to create, destroy and manage a SR. There is 2 main classes of storage, all the SR drivers inherited from them:

* file based (thin pro, using `.vhd` files), called `FileSR` (local ext, NFS, XOSAN are using this parent class)
* block based (thick pro, using LVM), called `LVMSR` (local LVM, iSCSI, HBA are using this one)

## ext4 example

We'll just make a copy of the ext3 current driver (called just `ext`) and modify it. An example result is visible here: https://gist.github.com/olivierlambert/83e2ab6a6e6d5c5115cb7c8d76381709

### Basic tests

When your driver is ready, you can test it:


1. add the py file in `/opt/xensource/sm`
1. make it executable for everyone (ugo+x)
1. make a symlink of this file to get a shortcut without the Python extension within the same folder
1. whitelist the driver name into `/etc/xapi.conf`, under the line `# Whitelist of SM plugins`
1. restart the toolstack

Now you should be able to create the SR with a `xe sr-create type=yournewSR` command. If it works as expected, then you can create an issue to ask for an integration into XCP-ng.