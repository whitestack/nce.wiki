# How to get AMD MxGPU working in XCP-NG 7.6

Enable SR-IOV in the server's BIOS

Install XCP-NG 7.6

Download Citrix XenServer from AMD's Drivers & Support page. (Currently version 1.0.5 for XenServer 7.4)

Copy the mxgpu-1.0.5.amd.iso to the XCP-NG host.  I used WinSCP and put the ISO  in the /tmp folder.

Install the supplemental pack:

`cd /tmp`

`xe-install-supplemental-pack mxgpu-1.0.5.amd.iso`

I don't remember if a reboot was needed.  I'd say reboot the XCP-NG server.

Assign an MxGPU to the VM from the VM properties page.  Go to the GPU section.  From the Drop down choose how big of a slice of the GPU you want on the VM and click OK

Start the VM and log into the guest OS and load the appropriate guest driver from AMD's Drivers & Support page.


Known working cards
* S7150x2









