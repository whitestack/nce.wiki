## XCP-ng 7.6

* same as XenServer 7.6: https://docs.citrix.com/en-us/xenserver/current-release/system-requirements/guest-os-support.html

## Additional Notes

### pfSense
Under `https://<your_host>/system_advanced_network.php` you have to check following options (check to disable):
* Hardware Checksum Offloading
* Hardware TCP Segmentation Offloading
* Hardware Large Receive Offloading

(Source: https://blog.werk21.de/en/2017/12/17/install-pfsense-24x-xen-ubuntu-1604)