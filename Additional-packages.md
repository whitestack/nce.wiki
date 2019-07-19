The controller domain (dom0) is a privileged linux VM, based on CentOS.

It is useful to add more packages to it, with precaution. The XCP-ng project offers some in its repositories, and other packages can be installed from CentOS, EPEL, or even third party repositories.

## XCP-ng packages vs Third party packages

We offer additional packages, not installed by default, in our repositories. Those are safe to install and will even get security or bugfix updates if needed.

## Rules

### 1. Never enable additional repositories

The [update process](https://github.com/xcp-ng/xcp/wiki/Updates-Howto) for XCP-ng assumes that **only XCP-ng repositories are enabled**. If you enable more repositories, updates may get pulled from there and overwrite XCP-ng packages and thus **break your system**.

**Warning**: some third party repositories are auto-enabled when installed. This is the case of EPEL, for example. Installing `epel-release` (the common way to enable it on CentOS) will automatically enable it. To solve this, EPEL repositories are added at system installation since XCP-ng 8.0, but they are *disabled*.

*But then, how to install from such additional repositories?*

You simply need to learn `yum`'s `--enablerepo` switch. Very handy, it enables one or more repositories **only for the current execution of the command**, without enabling the repo system-wide.

See section *How to install* below for practical details.

To disable a repository, edit `/etc/yum.repos.d/name_of_repo.repo` and set `enabled=0` where the value is `1`.

### 2. Prefer additional packages for XCP-ng's own repositories

We offer a number of additional packages ranging from [ZFS support](https://github.com/xcp-ng/xcp/wiki/ZFS-on-XCP-ng), [newer drivers](https://github.com/xcp-ng/xcp/wiki/Kernel-modules-policy#how-to-use-alternate-or-additional-modules) or [newer kernel](https://github.com/xcp-ng/xcp/wiki/Alternate-kernel), to small utilities such as `vim`, `joe`, `iperf`, `mc`, etc.

A list of such utilities is available at https://github.com/xcp-ng/xcp/issues/56#issuecomment-480337976. It is a wishlist from the community. The "action" column will tell you if the utility is available in XCP-ng repositories.

Packages installed from our repositories are:
* tested
* maintained (security/bugfix updates)

**Anything installed from outside XCP-ng repositories is at your own risk**

### 3. Do not overwrite existing packages from the system

Some repositories contain packages that have a higher version number than ours. `yum` will tend to want to install them over our packages. Always check that it is not trying to overwrite on of our packages.

### 4. Keep your dom0 minimal

The controller domain is not an all-purpose linux system. It must remain minimal to do what it is meant to do efficiently.
* Avoid bloat (do not attempt to transform it into a linux workstation. Use a VM instead.)
* Avoid CPU or RAM-intensive programs
* Avoid software that pulls in many dependencies
* Avoid any software that may interfere with the existing

### 5. Ask before

If you have [pro support](https://xcp-ng.com), ask there. As part of the support, additional supported packages may be provided. Else ask the community on the [forum](https://xcp-ng.org/forum/).

## How to install

TODO

## How to keep up to date

TODO

## Will I keep my additional packages upon system upgrade?

TODO