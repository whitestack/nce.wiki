# What is XCP-ng?

A long time ago there was the free hypervisor [Xen Cloud Platform - XCP](https://wiki.xen.org/wiki/XCP_Overview) and its commercial version Citrix XenServer. Later Citrix open sourced XenServer, so XCP was no longer needed and discontinued.

But since XenServer 7.3, Citrix removed a lot of features from the free version. The project founder Olivier Lambert wanted to have a free, community based, unrestriced open source hypervisor with the spirit of XCP and so he called his new project `XCP New Generation`, in short XCP-ng.

The goal of XCP-ng is to make a fully community backed version of XenServer, without any feature restrictions.

# Can I use XCP-ng on a USB-Stick (like ESXi)?

### Short answer
No

### Medium answer
No... well... hmm... uhmm... NO! :no_entry_sign:

### Long answer
XCP-ng writes a lot into local files and this writing will wear out your USB-Stick in a short amount of time:
* XAPI: the XenServer API database is changing a lot. Hence writing a lot, and believe me, USB sticks aren't really happy with that on the long run. Note: XAPI DB is what keep tracks on all XenServer "state", and it's replicated on each host (from the slave).
* Logs: XenServer keep a LOT of debug into into logs. For this part however, there is a workaround: use a remote syslog.

(source: comment from Olivier Lambert on the forum: https://xcp-ng.org/forum/post/1915) 