See https://xcp-ng.org/blog/2018/09/21/xcp-ng-new-install-features/

### Automated installation

For an automated install using an answer file (PXE or similar required), software raid can be enabled as follows:

```
<?xml version="1.0"?>
<installation mode="fresh" srtype="lvm">
    <raid device="md127">
        <disk>sda</disk>
        <disk>sdb</disk>
    </raid>
    <primary-disk>md127</primary-disk>
    <keymap>us</keymap>
    <source type="url">https://xcp-ng.org/install/</source>
    <admin-interface name="eth0" proto="dhcp" />
    <timezone>Europe/London</timezone>
    <root-password>secret</root-password>
</installation>
```

As an improvement and to delay the md resync (increasing install speed by about 500% on certain drives), we can use the following in the answer file

```
<script stage="installation-start" type="url">http://your-server/noresync.sh</script>
```

The no_resync script would do something like this

```
#!/bin/sh
echo 0 > /proc/sys/dev/raid/speed_limit_max
echo 0 > /proc/sys/dev/raid/speed_limit_min
```

Upon server reboot, normal md resync will take place.