We introduced experimental ZFS support in XCP-ng 7.5.

To make it work, you need to install experimental patched versions of `blktap` and `vhd-tool`:

```
yum install blktap vhd-tool --enablerepo="xcp-ng-extras"
```

(during 7.5 RC testing, use `yum install blktap vhd-tool --enablerepo="xcp-ng-extras-7.5"`)