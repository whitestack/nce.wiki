This is a draft/generic roadmap so far, things aren't sorted in any way, and there is no ETA for them

## In progress

* Full SMAPIv1 SR stack ZFS support (import/export left)
* Full Ceph support
* VDI export with compression (including `zstd`)
* Netdata listening on mgmt, in XCP-ng with [Xen metrics](https://github.com/netdata/netdata/pull/5660) (2019)

## Design/spec

## Done

* Netinstaller checking GPG (2019)
* `zstd` support for VM export/import (2019)
* `xfs` local SR support SMAPIv1 (2019)
* `ext4` local SR support SMAPIv1 (2019)
* More recent (4.9) kernel usage in dom0 (2018)
* Signed Windows PV tools (2018)
* Cloudstack compatibility (2018)
* Upgrade detection and upgrade with updater plugin (2018)
* Extra package repo (2018)

## Backlog

### Compute

* Faster Xen Motion (compression in `xenops`?)
* VM migration improvement [#145](https://github.com/xcp-ng/xcp/issues/145)
* more recent Xen in alternate repo

### Storage

* Coalesce process improvement (raw speed, rewrite, multicore?) [#127](https://github.com/xcp-ng/xcp/issues/127)
* Faster Xen Storage Motion (using on the fly compression for disk content? remove stunnel?)
* SMAPIv3 full ZFS driver (using pyzfs with it)
* NVMe driver for near bare metal perfs (specification in progress)
* smarctl alerts (specification in progress)
* General storage perf improvement
* Thin pro on block based SR (architectural review needed)

### Network

* DVSC appliance replacement (OpenFlow directly in the dom0, exposed in XAPI) [#175](https://github.com/xcp-ng/xcp/issues/175)
* VXLAN support
* GRE/VXLAN with IPSEC support (passphrase then certs)
* DPDK support

### API

* XAPI HTTP lib 1.1 replacement (removing stunnel)
* ISO upload in SR ISO
* JSON-RPC compression support

### Platform/Installer

* Conversion tool (facilitate migration to XCP-ng)
* Installer using `ext4` for dom0
* Installer allow join pool directly during install
* Expose repo URL/modification from XAPI (possibility to use XOA with `apt-cacher-ng`)
* Soft RAID status/alerting (via XAPI plugin?)