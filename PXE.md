## PXE installation in VirtualBox

To test the PXE in a VirtualBox environment you'll need to populate the [PXE special folder](https://www.virtualbox.org/manual/ch06.html#nat-tftp). Most of the content comes from the iso image.
```
/Users/nraynaud/Library/Virtualbox/TFTP
├── mboot.c32              <- from /boot/pxelinux
├── menu.c32               <- from /boot/pxelinux
├── pxelinux.cfg           <- mandatory name
│   └── default            <- config file
├── test.pxe               <- this is pxelinux.0 (from /boot/pxelinux) renamed to vmname.pxe 
└── xcp-ng                 <- most of it comes from /boot
    ├── efiboot.img
    ├── gcdx64.efi
    ├── grubx64.efi        
    ├── install.img        <- this is /install.img from the .iso
    ├── isolinux
    │   ├── boot.cat
    │   ├── isolinux.bin
    │   ├── isolinux.cfg
    │   ├── mboot.c32
    │   ├── memtest
    │   ├── menu.c32
    │   ├── pg_help
    │   ├── pg_main
    │   └── splash.lss
    ├── vmlinuz
    └── xen.gz
```

The configuration file pxelinux.cfg/default is as follow:
```
default xenserver
label xenserver
kernel mboot.c32 
append xcp-ng/xen.gz dom0_max_vcpus=1-2 dom0_mem=1024M,max:1024M com1=115200,8n1 console=com1,vga --- xcp-ng/vmlinuz xencons=hvc console=hvc0 console=tty0 answerfile=https://gist.githubusercontent.com/nraynaud/4cca5205c805394a34fc4170b3903113/raw/ install --- xcp-ng/install.img 
```

Here is the beginning of an answer file:
```
<?xml version="1.0"?>
<installation>
    <keymap>fr</keymap>
    <primary-disk>sda</primary-disk>
    <guest-disk>sda</guest-disk>
    <root-password>tototo2</root-password>
    <source type="local"></source>
    <admin-interface name="eth0" proto="dhcp" />
    <timezone>America/Phoenix</timezone>
</installation>
```
There is some more [documentation](https://docs.citrix.com/en-us/citrix-hypervisor/install/network-boot.html#create-an-answer-file-for-unattended-pxe-and-uefi-installation) on Citrix's website.
The answer file, sadly, can't be transmitted by TFTP (its protocol can only be ftp, http, https or file), so I used gist.
The installation files can come form the iso disk, but don't forget to alter the boot order such that the network is first.