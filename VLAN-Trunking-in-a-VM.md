# Overview
This document will describe how to configure a vlan trunk port for use in a vm running on xcp-ng.  The typical use case for this is you want to run your network's router as a vm and your network has multiple vlans.

With some help from others in the [forums](https://xcp-ng.org/forum/topic/729/how-to-connect-vlan-trunk-to-vm/11), I was able to get a satisfactory solution implemented using [pfSense](https://pfsense.org) and so this document will discuss how to implement this solution using pfSense as your router.  In theory, the same solution should apply to other router solutions, but it is untested.  Feel free to update this document with your results.

# Two Approaches
There are two approaches to vlans in xcp-ng.  The first is to create a vif for each vlan you want your router to route traffic for then attach the vif to your vm.  The second is to pass through a trunk port from dom0 onto your router vm.

## Multiple VIFs
By far, this is the easiest solution and perhaps the "offcially supported" approach for xcp-ng.  When you do this, dom0 handles all the vlan tagging for you and each vif is just presented to your router vm as a separate virtual network interface.  It's like you have a bunch of separate network cards installed on your router where each represents a different vlan and is essentially attached to a vlan access (untagged) port on your switch.  There is nothing special for you to do, this _just works_.  If you require 7 vifs or less for your router then this might be the easiest approach.

The problem with this approach is when you have many vlans you want to configure on your router.  If you read through the thread I linked to at the top of this page you'll notice the discussion about where I was unable to attach more than 7 vifs to my pfSense vm.  XO nor XCP-ng Center allow you to attach more than seven.  This appears to be some kind of limit somewhere in Xen.  Other users have been able to attach more than 7 vifs via cli, however when I tried to do this myself my pfSense vm became non-responsive once I added the 8th vif.  More details on that problem are discussed in the thread.

Another problem with this approach, perhaps only specific to pfSense, is that when you attach many vifs, you must disable tx offloading on each and every vif otherwise you'll have all kinds of problems.  This was definitely a red flag for me.  Initially I'm starting with 7 vlans and 9 networks total with short term requirements for at least another 3 vlans for sure and then who knows how many down the road.  In this approach, every time you have to create a new vlan by adding a vif to the vm, you will have to reboot the vm.

Having to reboot my network's router every time I need to create a new vlan is not ideal for the environment I'm working in; especially because in the current production environment running VMWare, we do not need to reboot the router vm to create new vlans.  (fwiw, I've come to xcp-ng as the IT department has asked me to investigate possibly replacing our VMWare env with XCP-ng.  I started my adventures with xcp-ng by diving in head first at home and replacing my home environment, previously ESXi, with xcp-ng.  Now I'm in the early phases of working with xcp-ng in the test lab at work.)

In conclusion, if you have seven or fewer vifs and you're fairly confident that you'll never need to exceed seven vifs then this approach is probably the path of least resistance.  On the other hand, if you know you'll need more than seven or fairly certain you will some day.  Or you're in an environment where you need to be able to create vlans on the fly then you'll probably want to proceed with the second alternative below.

This document is about the alternative approach, but a quick summary of how this solution works in xcp-ng:
* Make sure the pif connected to your xcp-ng server is carrying all the required tagged vlans
* Within XO or XCP Center, create multiple networks off of the pif, adding the vlan tag as needed for each vlan

## Adding VLAN Trunk to VM
The alternative approach involves attaching the vlan trunk port directly to your router vm.  This has the biggest advantage of not requiring a vm reboot each time you need to setup a new vlan.  