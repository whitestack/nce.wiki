For the full discussion about ZFS in XCP-ng, see this forum thread: https://xcp-ng.org/forum/topic/152/testing-zfs-with-xcp-ng

We introduced experimental ZFS support in XCP-ng 7.5.

This is experimental, use at your own risks!

To make it work, you need to install experimental patched versions of `blktap` and `vhd-tool`:

```
yum install blktap vhd-tool --enablerepo="xcp-ng-extras"
```
(during 7.5 RC testing, use `yum install blktap vhd-tool --enablerepo="xcp-ng-extras-7.5"`)

To go back to the base versions of blktap and vhd-tool: `yum downgrade blktap vhd-tool`

Once installed, note that future updates of those packages will still get installed from the `base` repository, not from `extras`, unless you activate the `extras` repository for updates. So you will have to run the above `yum install` command again after an update of `blktap` and/or `vhd-tool`. If you choose to activate the `extras` repository for updates, any package that has an experimental version in `extras` will get installed instead of that of `base`.