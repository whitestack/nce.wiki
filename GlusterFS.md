:stop_sign: WIP / DRAFT / Do not use in production :stop_sign: 

This is currently unsupported until an official GlusterFS package for XCP-ng is built!

# How to use a GlusterFS volume as a SR
(based on: https://webcache.googleusercontent.com/search?q=cache:NHrSrMK90X0J:https://blog.tancap.net/wordpress/%3Fp%3D140+&cd=7&hl=de&ct=clnk&gl=de&client=ubuntu (Google Search cache))

### You need
* running GlusterFS installation
* running XCP-g 7.6 Host
* happyness and patience

1.) Installation

```
yum --enablerepo=base install glusterfs glusterfs-fuse
wget https://raw.githubusercontent.com/vatesfr/glusterfs-driver/master/GlusterFS.py
cp GlusterFS.py /opt/xensource/sm/GlusterFSSR.py
chmod 755 /opt/xensource/sm/GlusterFSSR.py
python -O -m compileall /opt/xensource/sm/GlusterFSSR.py
python -m compileall /opt/xensource/sm/GlusterFSSR.py
ln -s /opt/xensource/sm/GlusterFSSR.py /opt/xensource/sm/GlusterFSSR
```
2.) Add glusterfs to the cleanup script
Find the line in the "daemonize" function in the `helpers` section: and add `glusterfs`
```
vi /opt/xensource/sm/cleanup.py

```
make it look like this:
```
["ext", "nfs", "ocfsoiscsi", "ocfsohba", "smb", "glusterfs"] 

```
compile cleanup.py
```
python -O -m compileall /opt/xensource/sm/cleanup.py
python -m compileall /opt/xensource/sm/cleanup.py

```


3.) Configuration

Edit `xapi.conf` and add `glusterfs`

```
sm-plugins=ext nfs iscsi lvmoiscsi dummy file hba rawhba udev iso lvm lvmohba lvmofcoe shm smb glusterfs
```

4.) Reboot your XCP-ng Host(s)

5.) Create SR

```
xe sr-create content-type=user type=GlusterFS name-label="NAME OF REPOSITORY" shared=true device-config:server=FIRST_GLUSTERFS_NODE:/GLUSTERFS_VOLUME_FOR_XCP device-config:backupservers=SECOND_GLUSTERFS_NODE:THIRD_GLUSTERFS_NODE device-config:fetchattempts=2
```
