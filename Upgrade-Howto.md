This page details how to upgrade to the latest version of XCP-ng from a previous release. Eg. 7.4 to 7.5.

For updates that don't change the version numbers (bugfixes, security fixes), see [[Updates Howto]]

Warnings:
* Always upgrade and reboot the pool master **FIRST**
* If HA (High Availability) is enabled, disable it before upgrading

## Using the installation ISO (recommended)
This is the standard XenServer way.

* Download the installation ISO from the [download page](https://xcp-ng.org/download/).
* [[Check the authenticity and the integrity of the downloaded ISO|How-to-check-the-authenticity-of-files-downloaded-from-XCP-mirrors#check-an-iso-image]]
* Follow the installation procedure on the [download page](https://xcp-ng.org/download/).
* When offered the choice, choose to upgrade your existing XCP-ng installation.

This will backup your system to the backup partition and reinstall the system from scratch on the system partition. Your XCP-ng configuration (VMs, storage repositories and so on) is retained. Any additional changes made by you to the system will be lost, so you will have to make them again.

If you can't boot from the ISO, there's an alternate method documented at the bottom of https://xcp-ng.org/blog/2018/06/11/migrate-from-xenserver-to-xcp-ng/.

Once installed, keep the system regularly updated (see [[Updates Howto]]). Do it once right after the installation because updates may already be available and fix bugs or security issues.

## From command line (experimental)
This method is still experimental, because there are more things that can go wrong when you upgrade 500 packages one by one than when you reinstall from scratch (which is what the installation ISO does, without losing your data of course). Upgrade via installation ISO is also the only upgrade method that creates a backup of the old system to a backup partition before installing the new version.

Prerequisites:
* Your dom0 system must either have access to updates.xcp-ng.org, or to a local mirror. In the latter case, make sure to update the `baseurl` values in `/etc/yum.repos.d/xcp-ng.repo` to make them point at the local mirror, and keep the mirror up to date, of course.
* If you have enabled third party repositories (CentOS, EPEL...) in the past, make sure to disable them before updating. Otherwise, core packages from your dom0 system can be overwritten with versions of packages that have not been tested in the context of XCP-ng, or lack specific patches. Set `enabled=0` in the relevant files in `/etc/yum.repos.d/`. Warning: when added, the EPEL repository is automatically enabled. Make sure to disable it right away and use this syntax instead to install anything from it: `yum install packagename --enablerepo='epel'`.
* Note: installing extra packages from outside the XCP-ng repositories can lead to various issues, including update or system upgrade problems, so make sure to:
  * install only packages that are known not to have any adverse effect on XCP-ng;
  * check the dependencies pulled by such packages: they must not overwrite existing packages in XCP-ng;
  * know you're doing it at your own risk and be prepared to fix any issues that would arise, especially unforeseen upgrade issues (we can't test upgrade scenarios if anything can be installed on your systems).

Once installed, keep your system regularly updated with `yum update` or via Xen Orchestra (see [[Updates Howto]]).

### From XCP-ng 7.4.1
As root:
```
wget https://updates.xcp-ng.org/7/xcp-ng-7.5.repo -O /etc/yum.repos.d/xcp-ng.repo
yum clean metadata
yum install xcp-ng-deps
yum update
# then reboot the host. ALWAYS REBOOT THE POOL MASTER FIRST.
```

### From XCP-ng 7.4.0
Same procedure as for 7.4.1, with one additional step before reboot:
```
# workaround a bug in old xcp-featured
yum reinstall xcp-featured
```

## Upgrade from XenServer
See https://xcp-ng.org/2018/06/11/migrate-from-xenserver-to-xcp-ng/