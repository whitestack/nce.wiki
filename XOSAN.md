### XOSAN

XOSAN is a turnkey solution for Virtual SAN. It isn't Open Source, but the driver itself is Open Source, what's not is the "logic" to make it work on one click. Further documentation found here: https://xen-orchestra.com/docs/xosan.html

The driver is for GlusterFS which can be found here: https://github.com/vatesfr/glusterfs-driver (it works well and it's resilient. The main drawback is that's fine for file serving or HTTP load, not DB.)

#### XOSANv2

XOSANv2 based on SMAPIv3 is on the horizon to have best of both worlds (decent perf AND resiliency).