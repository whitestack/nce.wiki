# Hardware Compatibility List (HCL)

## General

The same as Citrix (R) XenServer (R) at http://hcl.xenserver.org/

## Exceptions

### Network Cards

#### Emulex Corporation OneConnect NIC (Skyhawk) (rev 10) - 10Gbps NIC "OCe14102-NT"

- PCI-Vendor-ID: 10df
- PCI-Device-ID: 0720

Make sure firmware and driver version are on the same main version number, e.g. Firmware 11.2 <-> Driver 11.2

Known Issues (if the version numbers dont match)

* Card Lockup
    * pulling the network cable puts the card in a locked state, LED's keeps flashing; puting the cable back does nothing; network connection keeps lost
    * Solutions
        * Short Term: power off the host and pull power cords (the card needs to be complete powerless!, just switching the host OFF is not enough)
        * Long Term: Upgrade Firmware to match XCP-ng Driver version (for XCP-ng 7.5 -> 11.2.XXXXX)

