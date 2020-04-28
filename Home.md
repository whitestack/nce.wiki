# Welcome to the XCP-ng documentation!

XCP-ng is a high performance enterprise level hypervisor with a rich ecosystem.

**The official documentation has moved to https://xcp-ng.org/docs.**

It is possible to contribute to the documentation there (see contribution link at bottom of each page).

The wiki here can be used for user-contributed tips and howtos, which may then be promoted to the official docs. Texts must be your own, or copied from a source with a permissive license (and sourced). If in doubt, ask on the forum or IRC.

## Community
* Communication
  * Forum: https://xcp-ng.org/forum/
  * IRC: #xcp-ng and #xcp-ng-dev on irc.freenode.net
  * Newsletter: subscribe on https://xcp-ng.org
  * Blog: https://xcp-ng.org/news/

## Support
* Forum: https://xcp-ng.org/forum/
* Pro support: https://xcp-ng.com/
* [[FAQ]]
* [[Troubleshooting]]
    * [[Logfiles (and where to find them)|Logfiles]]
    * [[Important Systemfiles|Systemfiles]]
* [[How to report bugs]]

## General Documentation
* [[What's XCP-ng?|What's XCP-ng]]
* [[Features]] 
* [[Guest System Support]]
    * [[Guest tools]]
* [[Licenses]]
* [[Release Notes and Known Issues]]
* [[Releaseplan]]
* [[How to check the authenticity of files downloaded from XCP mirrors]]
* Installation:
  * [[Requirements]]
  * [[Installation Howto]]
  * [[Hardware Compatibility List (HCL)]]
  * [[PXE]]
  * [[Software RAID]]
  * [[Testing XCP-ng in Virtual Machine (Nested Virtualization)]]
* Update/Upgrade:
    * **Update** an existing system, apply patches: [[Updates Howto]]
    * **Upgrade** to a newer release of XCP-ng or from XenServer: [[Upgrade Howto]]
* After Installation:
    * [[Backup!! Metadata Backup!!|Backup]]
    * [[Create an ISO Repository]] (A place for ISO-Images)
    * [[Migrating From Other Hypervisors]]
    * [[Additional packages]]
    * [[Best Practices Guide]]
* [[Glossary, Explanation of Terms|Glossary,-Explanation-of-Terms]]

## Managing your XCP-ng
* Web management interface: [Xen Orchestra](https://xen-orchestra.com/docs/)
* Windows management client: [XCP-ng Center](https://github.com/xcp-ng/xenadmin/wiki)

## Storage
* [[Overview of storage in XCP-ng]]
* Experimental: [[ZFS on XCP ng 7.6 and later|ZFS-on-XCP-ng]]
* Experimental: [[Ceph on XCP ng 7.5 or later]]
* [[XOSAN]]
* [[FreeNAS|FreeNAS as Storage Repository (SR)]]

## Networking
* [[Overview of networking in XCP-ng]]
* [[Link Aggregation / Bonding / Etherchannel / Port Aggregation / Teaming|Link-Aggregation-or-Bonding-or-Etherchannel-or-Port-Aggregation-or-Teaming]]
* [[SR-IOV]] (Single-root input/output virtualization)
* [[Alternate network drivers|Alternate-drivers#network-drivers]]
* [[pfSense in a VM]]
* [[VLAN Trunking in a VM]]
* [[Add extra route to a network]]

## Compute
* [[NUMA Affinity]]

## API
* [[XAPI tuning]]

## Miscellaneous
* [[Docker in XCP-ng]]
* [[USB Pass-Through]]
* [[PCI Passtrough]]
* [[MxGPU]]
* [[High Availability]]
* [[VM Auto-Start|VM-Auto-Power-On]] - do NOT use on pools with enabled HA!
* [[Temperatures, etc: lm-sensors|lm_sensors]]
* [[Installing the xe guest utilities in FreeNAS]]
* [Partners, sponsors and XCP-ng ecosystem](https://xcp-ng.com/about.html)

## Development
### Organisational
* [[Roadmap|https://github.com/xcp-ng/xcp/wiki/Roadmap]]
* [[Development process tour]]
* [[Git Repositories]]
* [[Mirrors]]
### HowTo / Concepts
* [[How to (re)build a RPM package]]
* [[Custom kernel driver Howto]]
* [[Client Tools Development]]
* [[Concepts (Development Ideas)]]
* [[Alternate kernel|Alternate kernel]]
* [[Serial Console for nested XCP NG]]
* [[Modifying the installer]]
* [[Creating legacy storage drivers]]
* [[Building the XAPI locally]]
