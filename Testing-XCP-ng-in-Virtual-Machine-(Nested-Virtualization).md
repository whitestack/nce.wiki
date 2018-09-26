This page details how to install XCP-ng under the differents market hypervisor, in order to test the solution before a bare-metal installation.

Warning : **_This practice is not recommended for production, nested virtualization has only tests/labs purpose._**

## Nested XCP-ng using VMware (ESXi & Workstation Pro)

_The following steps can be performed under VMware Workstation Pro, the settings will remain the same but the configuration will be slightly different. We will discuss this point at the end of this section about VMware._

### Networking settings
    
The first step, and without a doubt the most important step, will be to modify the virtual network configuration of our ESXi host. Without this configuration, the network will not work for your virtual machines running on your nested XCP-ng.

   * Start by going to the network settings of your ESXi host.

     ![ESXi Networking Panel](https://image.noelshack.com/fichiers/2018/36/3/1536147884-1.png)
   
   * Then select the **port group** on which your XCP-ng virtual machine will be connected. By default, this concerns the 
     vSwitch0 and the '**VM Network**' group port.
     
     Click on the "Edit Settings" button to edit the parameters of this port group. 

     **Here is the default settings** : 

     ![ESXi Port Group Settings](https://image.noelshack.com/fichiers/2018/36/3/1536148176-2.png)

   * Click on the **Accept** checkbox for Promiscuous mode. 
   * Save this settings by using the Save button at the bottom of the window.

   A little explanation from the VMware documentation website : [Promiscuous mode under VMware ESXi](https://docs.vmware.com/en/VMware-vSphere/6.0/com.vmware.vsphere.security.doc/GUID-92F3AB1F-B4C5-4F25-A010-8820D7250350.html)

   **These settings can be done at the vSwitch itself (same configuration menu). By default, the group port inherits the vSwitch settings on which it is configured. It all depends on the network configuration you want to accomplish on your host.**


### XCP-ng virtual machine settings

Once your host's network is set up, we'll look at configuring the XCP-ng virtual machine.

   * Create a virtual machine and move to the "Customize settings" section. Here a possible virtual machine configuration : 

     ![XCP-ng VM settings](https://image.noelshack.com/fichiers/2018/36/3/1536149747-4.png) 

   * Then edit the CPU settings and check the "**Expose hardware assisted virtualization to the guest OS**" box in the 
     "**Hardware Virtualization**" line. 
     
     ![CPU Advanced settings - XCP-ng VM](https://image.noelshack.com/fichiers/2018/36/3/1536150139-5.png)

     _Enable virtualized CPU performance counters can be checked if necessary_ : [VMware CPU Performance Counters ](https://kb.vmware.com/s/article/2030221)

   * For the other virtual machine settings, some explanations :
     * Dual CPU sockets for improving vCPU performance. 
     * **The virtual disk must be at least 60 GB in size to install XCP-ng !**
     * **LSI Logic SAS** controller is choosen to maximize at possible the compatibility and the performance. vNVMe 
       controller works too, it can reduce CPU overhead and latency. **PVSCSI controller won't work**. 
     * **Unlike the PVSCSI controller, the VMXNET3 controller works with XCP-ng**. It will be useful if heavy network 
       loads are planned between different XCP-ng virtual machines (XOSAN)

   * Finally, install XCP-ng as usual, everything should work as expected. After installation, your XCP-ng virtual machine 
     is manageable from XCP-ng Center or Xen Orchestra. 

     ![XCP-ng Center Final](https://image.noelshack.com/fichiers/2018/36/3/1536152208-6.png)

   * You can then create a virtual machine and test how it works (network especially).

     ![Test Debian VM](https://preview.ibb.co/hcWN0U/Capture.png)

### Configuration under VMware Workstation Pro 14

   * Create a XCP-ng virtual machine like in ESXi.
   * Check the following CPU setting : **Virtualize Intel VT-x/EPT or AMD-V/RVI**

     ![Workstation Pro CPU Settings](https://image.noelshack.com/fichiers/2018/36/3/1536153480-8-1.png)

   * An additional option is to be added to the virtual machine's .vmx file. You will also add the option to enable 
     promiscuous mode for the virtual machine.

     **hypervisor.cpuid.v0 = "FALSE"** : Addition to the checked CPU option on Workstation
     **ethernet0.noPromisc = "FALSE"** : Enable Promiscuous Mode

     _**Be careful, 'ethernet0' is the name of the bridged network interface of my virtual machine, remember to check that it's the same name in your .vmx file (search the 'ethernet' string using your favorite text editor).**_


   * If you want to use the VMXNET3 card, this is possible. For this you must also modify the .vmx file of your XCP-ng virtual machine.

     Replace _**ethernet0.virtualDev = "e1000"**_ by _**ethernet0.virtualDev = "vmxnet3"**_

   * Check if the virtual machine correctly works by trying to connect using XCP-ng Center and by creating a virtual machine on your nested XCP-ng.

     ![XCP Workstation 14 Correctly Working](https://preview.ibb.co/dCikLU/11.png)

## Nested XCP-ng using QEMU/KVM 

### Checking if nested virtualization is enabled

* The first step is to verify that nested virtualization is enabled on your host. By default, it is disabled in the majority of cases.

  To check the status of nested virtualization on Intel CPU :

       cat /sys/module/kvm_intel/parameters/nested

     _Simply replace "kvm_intel" with "kvm_AMD" if your host has an AMD CPU._

  If the command returns you:
   - **1** or **Y** : Nested virtualization is **enabled**.
   - **0** or **N** : Nested virtualization is **disabled**.

### Enabling nested virtualization

**Please check that no virtual machine is running before handling the KVM modules !**

The following commands are running with root user, but you can use privilege elevation with sudo.

  **Intel CPU**

* Unloading the kvm_intel module :

       modprobe -r kvm_intel

* Activate the nested virtualization feature :

       modprobe kvm_intel nested=1

* The previous step only enables nested virtualization during the active session. When restarting, it will no longer be activated. To enable it permanently, add/uncomment the following line to the /etc/modprobe.d/kvm.conf file :

       options kvm_intel nested=1

 **AMD CPU**

* Unloading the kvm_intel module :

       modprobe -r kvm_amd

* Activate the nested virtualization feature :

       modprobe kvm_amd nested=1

* Add/uncomment the following line to the /etc/modprobe.d/kvm.conf file :

       options kvm_amd nested=1


## Nested XCP-ng using Microsoft Hyper-V (Windows 10 / Windows Server 2016)

_Work in Progress_



