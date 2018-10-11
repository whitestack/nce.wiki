# After Upgrade

## Some of my VMs do not start. Error: "This operation cannot be performed because the specified virtual disk could not be found."

#### Cause
It's mostly releated to an inserted iso that is no longer accessible.

#### Solution
Eject the iso on those VM's.

## I had some scripts/tools installed and after the upgrade all is gone! Help!

#### Cause
XCP-ng iso upgrade is a reinstall that saves only your XAPI database (Settings/VM Metadata).
But it also creates a full backup of your previous XCP-ng/XenServer installation on a second partition, in most cases it's /dev/sda2.

#### Solution
To access the backup (with all your tools and modifications) just mount the backup partition (mostly /dev/sda2) and copy your data back.