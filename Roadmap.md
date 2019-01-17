This is a draft/generic roadmap so far, things aren't sorted in any way, and there is no ETA for them

## In progress

* `zstd` support for VM export/import
* Full legacy SR stack ZFS support (import/export left)
* Full Ceph support

## Design/spec

* Installer using `ext4` for dom0

## Done

* ~~`ext4` support~~ (in testing)
* ~~Upgrade detection and upgrade with updater plugin~~ (done)
* ~~Extra package repo~~ (done)
* ~~Signed Windows PV tools~~ (done)
* ~~Latest kernel usage in dom0~~ (done for 4.9)

## Backlog

* Installer allow join pool directly during install
* Conversion tool (facilitate migration to XCP-ng)
* Soft RAID status/alerting (via XAPI plugin?)
* Expose logs via XAPI
* Thin pro on block based SR (architectural review needed)
* Expose repo URL/modification from XAPI (possibility to use XOA with `apt-cacher-ng`)
* General storage perf improvement
* Coalesce process improvement (raw speed, rewrite, multicore?)
* VXLAN support
* SMAPIv3 full ZFS driver (using pyzfs with it)
* NVMe driver for near bare metal perfs (specification in progress)
* smarctl alerts (specification in progress)
