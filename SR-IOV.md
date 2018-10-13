Draft!

# Requirements

* SR-IOV / ASPM compatible mainboard
* SR-IOV compatible CPU
* SR-IOV compatible network card
* SR-IOV compatible drivers for XCP-ng

# Limitations

* Live Migration of a VM using SR-IOV is not longer possible

# Planning

TBD

# Setup

1. enable SR-IOV in your BIOS
2. enable ASPM (seem to be needed acording to https://www.juniper.net/documentation/en_US/contrail3.1/topics/concept/sriov-with-vrouter-vnc.html and https://www.supermicro.com/support/faqs/faq.cfm?faq=26448)
2. enable SR-IOV in your network card firmware
3. TBD


# Knowledge

* https://support.citrix.com/article/CTX235044
* https://wiki.xen.org/wiki/Network_Throughput_and_Performance_Guide#Using_SR-IOV
* https://en.wikipedia.org/wiki/Single-root_input/output_virtualization