## Known issues from Citrix Hypervisor
See [Citrix Hypervisor's known issues](https://docs.citrix.com/en-us/citrix-hypervisor/whats-new/known-issues.html) (link only valid for the latest release of Citrix Hypervisor). Most apply to XCP-ng.

Some exceptions:
* The errors due to to `xapi-wait-init-complete.service` not being enabled were already fixed during XCP-ng 8.1's beta phase.
* Issues related to Citrix-specific things like licenses or GFS2 do not apply to XCP-ng.
* Though not mentioned yet in their known issues (as of 2020-03-30), an update of CH 8.0 to CH 8.1 using the update ISO fails at enabling the `chronyd` service. In XCP-ng 8.1, updated from 8.0 using `yum`, we fixed that issue before the release.

## Other known issues
### Slow boot times when the ntp server cannot be reached
If the ntp server can't be reached, the `chrony-wait` service may stall the boot process for up to 10 minutes before it gives up.
Reported to Citrix: https://bugs.xenserver.org/browse/XSO-981

## Being investigated
* No connection possible from management clients (note: the title of the thread is not the actual issue): https://xcp-ng.org/forum/topic/2797/xcp-ng-8-1-clean-install-missing-stunnel4 and https://xcp-ng.org/forum/topic/2805/new-installation-can-t-connect-from-xcp-ng-center-or-xo-no-network-interface
* Some updated hosts that can't start any VMs (NO_HOST_AVAILABLE, HOST_NOT_LIVE): https://xcp-ng.org/forum/topic/2801/upgrade-from-8-0-to-8-1-failed