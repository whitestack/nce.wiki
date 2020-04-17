XCP-ng occasionnally provides alternate drivers for users who have issues with the main drivers installed with XCP-ng.

Those driver packages can be installed alongside the main packages and will take precedence gracefully.

Note: there is another way, albeit more experimental, to use alternate drivers: [[use our experimental alternate kernel|Alternate Kernel]].

# How to use them

In this section we provide instructions that are common to all the provided drivers. 

Just replace `package-name` with the actual package name.

## Installation
```
yum install package-name
```

## Activation
The simplest way is to `reboot`.

Else, if you know the module name, you can unload it from the kernel and reload it.
```
modprobe -r module-name
modprobe -v module-name
```

## Uninstallation
If the driver does not work as intended, just remove the package from the system and follow the "Activation" steps above.
```
yum remove package-name
```

## Updates
The alternate drivers may get updated to newer versions when the system is updated or upgraded. If that causes regressions, please open a bug report.

## System Upgrades
Upgrades **using the installation ISO** will not retain the alternate driver package, so remember to re-install it after the upgrade if it's still needed (the main driver may have been updated too and make the alternate driver useless in your case).

Upgrades **using the `yum` method** will retain the alternate driver package, unless we stop providing it (usually, because the main driver will have been updated too). If the alternate driver is retained, it may have changed versions, so you may still need to consider going back to the main driver. If after an upgrade no driver works correctly for your system anymore, open a bug report.

# Network drivers
This list is maintained for the latest release of XCP-ng. Those packages may be or not be available for older releases.

Packages: 
* `bnxt_en` driver: `broadcom-bnxt-en-alt`

Update: in 8.1 more are available. List to be updated.