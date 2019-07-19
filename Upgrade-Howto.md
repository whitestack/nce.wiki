This page details how to upgrade to the latest version of XCP-ng from a previous release. Eg. 7.4 to 7.6.

For updates that don't change the version numbers (bugfixes, security fixes), see [[Updates Howto]]

## Warnings
* Always upgrade and reboot the pool master **FIRST**
    * DON'T use the `Maintenance Mode` in XCP-ng Center. It moves the poolmaster to another host, which has to be avoided in the upgrading procedure.
* If HA (High Availability) is enabled, disable it before upgrading.
* Eject CDs from your VMs before upgrading [to avoid issues](https://xcp-ng.org/forum/topic/174/upgrade-from-xenserver-7-1-did-not-work): `xe vm-cd-eject --multiple`.
* [[Update your pool with the latest updates|Updates Howto]] **before** upgrading, and reboot or restart the toolstack, depending on the nature of the installed updates.
* [[Install the latest updates|Updates Howto]] **after** upgrading.

## Known issues that can affect upgrades
* When upgrading from *XCP-ng 7.5 or lower* or from *XenServer*, **it is very important to make sure clustering is not enabled on your pool**. It's a functionality that relies on proprietary software and that is not available in XCP-ng, and having it enabled before the upgrade will lead to XAPI being unable to start due to unexpected data in the database. If it is enabled or you already upgraded, see [this comment](https://github.com/xcp-ng/xcp/issues/94#issuecomment-437838544).
* If you are upgrading to XCP-ng 7.6 using the installation ISO, make sure to [[update|Updates Howto]] each host just after the upgrade and then reboot again to get the latest fixes. This will fix an issue with **live migration** that has been fixed **after** the release of XCP-ng 7.6: https://github.com/xcp-ng/xcp/issues/72.
* XenServer (and XCP-ng) 7.6 has a regression that makes live migration with storage motion crash guests that are based on the "Other installation media" template when the source host has a version lower than 7.6 ([reported here to Citrix](https://bugs.xenserver.org/browse/XSO-924)). **This bug has been fixed in latest XCP-ng 7.6 updates**.

## Using the installation ISO (recommended)
This is the standard XCP-ng way.

It will backup your system to the backup partition and reinstall the system from scratch on the system partition. Your XCP-ng configuration (VMs, storage repositories and so on) is retained.

**Any additional changes made by you to the system will be lost, so you will have to make them again.**

Steps:
* Download an installation ISO from the [download page](https://xcp-ng.org/download/). Choose either the standard installer or the network installer.
* [[Check the authenticity and the integrity of the downloaded ISO|How-to-check-the-authenticity-of-files-downloaded-from-XCP-mirrors#check-an-iso-image]].
* Follow the installation procedure on the [download page](https://xcp-ng.org/download/).
* When offered the choice, choose to upgrade your existing XCP-ng installation.
* After the upgrade completed, reboot your host and then [[install the updates|Updates Howto]] that have been released after the installation ISO was created, and reboot. They can fix bugs and/or security issues.

If you can't boot from the ISO, there's an alternate method documented at the bottom of https://xcp-ng.org/blog/2018/06/11/migrate-from-xenserver-to-xcp-ng/.

Once installed, **keep the system regularly updated** (see [[Updates Howto]]).

## From command line
**/!\ Supported across minor releases (e.g. from 7.4 to 7.6), but not supported across major releases (e.g. from 7.6 to 8.0).**

Though it's been successfully tested by numerous people, this method is still considered *slightly riskier* than using the installation ISO, for a few reasons:
- this upgrade method **does not create a backup of your system**, unlike an upgrade via the installation ISO, so there's no possible return to the previous version (unless reinstalling it from scratch and reconfiguring it).
- there are more things that can go wrong when you upgrade lots of packages one by one than when you reinstall from scratch (which is what the installation ISO does, without losing your data of course).
- additional packages installed on the system from CentOS, EPEL or third party repositories can sometimes make the upgrade fail.

On the plus side, it's a lot *faster* provided you have a decent internet connection or a local mirror, and changes you have made to the host are retained.

Once upgraded, **keep your system regularly updated** (see [[Updates Howto]]) until the next upgrade.

### Prerequisites
#### Access to the repository (obviously)
Your dom0 system must either have access to updates.xcp-ng.org, or to a local mirror. In the second case, make sure to update the `baseurl` values in `/etc/yum.repos.d/xcp-ng.repo` to make them point at the local mirror, and keep the mirror up to date, of course.

#### Be cautious with third party repositories and packages
If you have enabled third party repositories (CentOS, EPEL...) in the past, make sure to **disable** them before updating. Otherwise, core packages from your dom0 system can be overwritten with versions of packages that have not been tested in the context of XCP-ng, or lack specific patches. 

Set `enabled=0` in the relevant files in `/etc/yum.repos.d/`. Warning: when added, the EPEL repository is automatically enabled. Make sure to disable it right away and use this syntax instead to install anything from it: `yum install packagename --enablerepo='epel'`.

In any case, installing extra packages from outside the XCP-ng repositories can lead to various issues, including update or system upgrade problems, so make sure to:
* install only packages that are known not to have any adverse effect on XCP-ng (when in doubt, [ask on the forum](https://xcp-ng.org/forum/) or check with your [pro support](https://xcp-ng.com/));
* check the dependencies pulled by such packages: they must not overwrite existing packages in XCP-ng;
* know that you are doing it at your own risk and be prepared to fix any issues that would arise, especially unforeseen upgrade issues (we can't test upgrade scenarios where unknown packages are installed on the system).

More at [[Additional packages]].

### Precautions
The [precautions that apply to regular updates](https://github.com/xcp-ng/xcp/wiki/Updates-Howto#precautions) also apply to the upgrade process.

Check them carefully.

### Upgrade instructions

Let's start: open a terminal to your XCP-ng server, as root.

#### 1. Import the public key if needed *(only if current installed version < 7.6)*

Since XCP-ng 7.6, your system needs to know our public key to be able to verify the authenticity of repository metadata and RPMs. If your system's version is currently lower than 7.6, you need to import the key first:

* Follow the steps at [[How-to-check-the-authenticity-of-files-downloaded-from-XCP-mirrors#import-the-public-key]]
* Also copy the downloaded key to /etc/pki/rpm-gpg/RPM-GPG-KEY-xcpng, that's where yum will expect to find it
  ```
  cp RPM-GPG-KEY-xcpng /etc/pki/rpm-gpg/RPM-GPG-KEY-xcpng
  ```

Done? Good. You won't have to do it again.

#### 2. Download and verify the yum `.repo` file
We will download the repository file that will tell yum where to download the packages from, and we will verify its authenticity and its integrity.

* Define the target version, replacing X and Y as appropriate:
  ```
  export VER=X.Y
  ```
  
  Example:
  ```
  export VER=7.6
  ```
  
In the commands below your shell will automatically replace `$VER` with the value that you defined.

* Download the files
  ```
  wget https://updates.xcp-ng.org/7/xcp-ng-$VER.repo -O xcp-ng-$VER.repo
  wget https://updates.xcp-ng.org/7/SHA256SUMS -O SHA256SUMS
  wget https://updates.xcp-ng.org/7/SHA256SUMS.asc -O SHA256SUMS.asc
  ```
* Follow the steps at [[How-to-check-the-authenticity-of-files-downloaded-from-XCP-mirrors#check-a-repository-repo-file]]
* Install the verified repository file so that yum uses it.
  ```
  cp xcp-ng-$VER.repo /etc/yum.repos.d/xcp-ng.repo
  # help yum taking the change into account immediately
  yum clean metadata 
  ```

#### 3. Upgrade the system's packages
```
yum update
```

/!\ Do not run this from an interactive shell directly started from the XCP-ng console (XSConsole). If the updates include an updated `xsconsole` package, the console will be automatically restarted, thus killing the `yum` process in the middle of the update and [leaving the RPM database in an inconsistent state](https://github.com/xenserver/xsconsole/issues/12). Better run it from an ssh session.

Note: if your current installed version is 7.5 or lower, you will have to accept the use of the GPG key we installed in step 1, several times. Say yes. Alternatively `yum update -y` will automatically answer 'yes' to all questions, but you'll miss a chance to check the list of upgraded packages before they are actually installed.

#### 4. Workaround an upgrade bug in XCP-ng 7.4.0 *(only if current installed version = 7.4.0)*
Skip this step if your current installed version is >= 7.4.1.
```
# workaround a bug in old xcp-featured
yum reinstall xcp-featured
```

#### 5. Reboot the host
**ALWAYS REBOOT THE POOL MASTER FIRST.**

## Upgrade from XenServer

See the [dedicated Wiki section](https://github.com/xcp-ng/xcp/wiki/Upgrade-from-XenServer).