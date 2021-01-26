# On Console

This assumes that you have enough disk space in some partition before you create a local ISO repository. Do not just pick a directory on your root partition. Filling your root partition will be very bad.

### Optional: Create an LVM logical volume, format it, and mount it

You only do this if you're using local disk on a host. If you have a network volume (e.g., NFS or SMB) you don't do this step.

#### On the XCP-ng host with the physical disk

Connect to your XCP-ng host that has the local disk via `ssh`. This might be the master in your pool. It might be a slave.

```shell
# Set these according to your preferences
export SIZE="20G"
export NAME="LocalISO"
```

Run `sudo vgs`. Find and manually pick the VG where you want your Local ISO partition. Create that variable, too.
```shell
export VG="VG_XenStorage-abcdefa-aaaa-bbbb-cccc-4fa26e2e0765"
sudo mkdir /${NAME}
sudo lvcreate -L ${SIZE} -n ${NAME} \
    --config global{metadata_read_only=0} ${VG}
```
If you run `sudo lvs`, you should see your logical volumne called `${NAME}`

This next command is a tiny bit dangerous because of the wildcard. You can also fully specify the path.
```shell
sudo mkfs.ext4 /dev/mapper/*-${NAME}
sudo mount /dev/mapper/*-${NAME} /${NAME}
``` 

Now you need to edit your `/etc/fstab` file to make this mount at boot time always.

### Making the Directory Available as a Legacy ISO SR

#### On the Master Host
These instructions assume that there is some local filesystem on your XCP-ng host. Either you followed some instructions above to make a filesystem, or you did something else that we haven't talked about (e.g., dedicating a hard disk or something).

If you have just one XCP-ng system, then "master" and "slave" are the same host. But if you are using local disk on a slave system, you still run these command on the master. These instructions are the same regardless of whether you have 1 or many XCP-ng hosts.

Run `sudo xe host-list`. Manually pick the host UUID that physically has the disk and add it here
```shell
export HOSTUUID="abcdefab-0000-1111-2222-4ed0c5dc3bda"
export LOCALDIR="/LocalISO" # or whatever your directory is on your host
export STORNAME="slave-${NAME}" # or whatever you want to name it

sudo xe sr-create name-label="${STORNAME}" type=iso host-uuid="${HOSTUUID}" \
  device-config:location="${LOCALDIR}" device-config:legacy_mode=true \
  content-type=iso
```

You should be able to see it in Xen Orchestra. Or, you can see it by running
```shell
sudo xe sr-list
```

# With XOA


For this guide you will need [Xen Orchestra](https://xen-orchestra.com/#!/xo-features/webinterface) - You can use the pre-built appliance, or use [XO from sources](https://xen-orchestra.com/docs/from_the_sources.html). Once you have Xen Orchestra running and connected to your pool, select the plus icon on the left and click Storage:

![storage-01](https://i.imgur.com/usNk8en.png)

On this new page simply select your host, give the storage a name & description, then select "local" under the ISO SR type:

![storage-02](https://i.imgur.com/mYfJVXO.png)

Now simply enter a path to a directory on your hypervisor you would like to use to store ISOs. Keep in mind the default root partition of dom0 is only 18GB, so if you need to store many ISOs you will need to create a new mount of your own and enter its path here, then click the create button: 

![storage-03](https://i.imgur.com/qbBiWJP.png)


That's it! You now have a local ISO storage repository. Any ISOs you upload to this folder will be usable for VM installation: 

![storage-04](https://i.imgur.com/V72zaZg.png)

# Using the Local ISO Storage


Now when you want to start up a VM based on one of your ISO images, you have to get that image into your Local ISO directory some how. You can use `scp` or `curl` or `wget` or whatever you need to. Remember that XCP-ng is picky. It won't notice everything. Only files that end `.iso` will be found. You can put spaces in the file names or whatever you need, to make it clear what the ISO image is. E.g., `FreeBSD-12.2-RELEASE ISO Image.iso`.

### Rescan Using Xen Orchestra

Before you can refer to the ISO, you have to make XCP aware of it. You'll need to rescan.
1. Login in Xen Orchestra
2. Navigate to the Storages list
3. Select the ISO SR
4. Select the _rescan_ button for that SR

### Rescan Using the Command Line

1. Run `xe sr-list` and find your ISO's UUID
2. Run `xe sr-scan uuid=[your uuid]` and it will refresh the list
3. You can get a list of ISOs that have been found by running `xe cd-list`
