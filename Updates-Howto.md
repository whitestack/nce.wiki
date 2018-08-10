This page details how to keep your XCP-ng system updated (bug fixes and security fixes) between major upgrades.

Note that currently we stop releasing updates to the `n-1` version when the `n` version is released (e.g. `7.4` when `7.5` was released). So to benefit from bugfixes and security fixes, one has to [[upgrade|Upgrade Howto]].

## From command line
Simply run this on each server, starting with the pool master:
```
yum update
```

## From Xen Orchestra
[See this blog post](https://xen-orchestra.com/blog/xcp-ng-updates-from-xen-orchestra/#updatesviaxenorchestra).

## When to reboot?
There is currently no way for XCP-ng to automatically tell you if a reboot is required.

The safest way is to reboot everytime an update is installed.

Else base your decision on an educated guess. Look at the list of the updated packages (`yum update` always tells you) and then decide:
* Was there a kernel update? If so, reboot. Those are usually security fixes that require a reboot.
* Were `xen-hypervisor` and/or other `xen-*` packages updated? Reboot too.
* Other low-level packages may require a reboot too, for example `glibc`.
