This is a draft/generic roadmap so far, things aren't sorted in any way, and there is no ETA for them

## In progress

* Full SMAPIv1 SR stack ZFS support (import/export left)
* Full Ceph support
* VDI export with compression (including `zstd`)
* Netdata in XCP-ng with Xen metrics

## Design/spec

* Installer using `ext4` for dom0

## Done

* `zstd` support for VM export/import (2019)
* `xfs` local SR support SMAPIv1 (2019)
* `ext4` local SR support SMAPIv1 (2019)
* More recent (4.9) kernel usage in dom0 (2018)
* Signed Windows PV tools (2018)
* Cloudstack compatibility (2018)
* Upgrade detection and upgrade with updater plugin (2018)
* Extra package repo (2018)

## Backlog

* VM migration improvement [#145](https://github.com/xcp-ng/xcp/issues/145)
* Coalesce process improvement (raw speed, rewrite, multicore?) [#127](https://github.com/xcp-ng/xcp/issues/127)
* Faster Xen Storage Motion (using on the fly compression for disk content? remove stunnel?)
* Installer allow join pool directly during install
* Conversion tool (facilitate migration to XCP-ng)
* Soft RAID status/alerting (via XAPI plugin?)
* Expose logs via XAPI
* Faster Xen Motion (compression in `xenops`?)
* Thin pro on block based SR (architectural review needed)
* Expose repo URL/modification from XAPI (possibility to use XOA with `apt-cacher-ng`)
* General storage perf improvement
* DVSC appliance replacement (OpenFlow directly in the dom0, exposed in XAPI)
* VXLAN support
* SMAPIv3 full ZFS driver (using pyzfs with it)
* NVMe driver for near bare metal perfs (specification in progress)
* smarctl alerts (specification in progress)
* more recent Xen in alternate repo
* ISO upload in SR ISO
* XAPI HTTP lib 1.1 replacement (removing stunnel)