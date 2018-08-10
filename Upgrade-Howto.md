This page details how to upgrade to the latest version of XCP-ng from a previous release. Eg. 7.4 to 7.5.

For updates that don't change the version numbers (bugfixes, security fixes), see [[Updates Howto]]

## Upgrade from XCP-ng 7.4

Warnings:
* Always upgrade and reboot the pool master **FIRST**
* If HA is enabled, disable it before upgrading

### Recommended way: using the installation ISO
* Download the installation ISO from the [download page](https://xcp-ng.org/download/).
* Check the integrity of the downloaded ISO, using the MD5 sum or better yet the SHA256 sum if available.
* Follow installation procedure on the [download page](https://xcp-ng.org/download/).

Once installed, keep it updated with `yum update` or via Xen Orchestra (see [[Updates Howto]]). Do it once right after the installation because updates may already be available and fix bugs or security issues.

### Experimental way: from command line
This method is still experimental, because there are more things that can go wrong when you upgrade 500 packages one by one than when you reinstall from scratch (which is what the installation ISO does, without losing your data of course). Upgrade via installation ISO is also the only upgrade method that creates a backup of the old system to a backup partition before installing the new version.

Here are the steps, as root:
```
wget https://updates.xcp-ng.org/7/xcp-ng-7.5.repo -O /etc/yum.repos.d/xcp-ng.repo
yum install xcp-ng-deps
yum update
# then reboot the host. ALWAYS REBOOT THE POOL MASTER FIRST.
```

Once installed, keep it updated with `yum update` or via Xen Orchestra (see [[Updates Howto]]). No need to do it right after the upgrade since updates repositories are taken into account during upgrade already.

## Upgrade from XenServer
This is exactly like upgrading to a newer XenServer version. Just insert the ISO and follow the instructions! More details are available on the [Download Page](https://xcp-ng.org/download/).