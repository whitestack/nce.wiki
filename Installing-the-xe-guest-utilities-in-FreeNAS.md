FreeNAS is a locked-down version of FreeBSD, with many packages disabled to ensure a more stable environment for the fileserver. `xe-guest-utilities` is part of the packages that are **not** available in FreeNAS. But because it's based on FreeBSD, the packages from that OS can be installed, at your own risk. This is not a big issue for this particular package, because it's a _leaf_ in the chain of dependencies - nothing in FreeNAS depends on it.

To install it, you just have to enable the FreeBSD repo first:
```bash
# sed 's/enabled: no/enabled: yes/' /usr/local/etc/pkg/repos/FreeBSD.conf
# pkg install xe-guest-utilities
```

If you are using FreeNAS v11.2, you also have to disable the local package repository [to avoid an issue in that particular release](https://www.justinsilver.com/random/fix-pkg-on-freenas-11-2/) before running `pkg install`:
```bash
# sed 's/enabled: yes/enabled: no/' /usr/local/etc/pkg/repos/local.conf
```

After the install, revert to the previous settings to avoid surprises down the road:
```bash
# sed 's/enabled: yes/enabled: no/' /usr/local/etc/pkg/repos/FreeBSD.conf
# sed 's/enabled: no/enabled: yes/' /usr/local/etc/pkg/repos/local.conf
```

Once the package is installed, you need to tell FreeNAS to start the `xe-daemon` process when starting:
1. Go to _Tasks -> Init/Shutdown Script_
2. Create a new task with the following settings:
  a. Type: _Command_
  b. Command: `/usr/local/sbin/xe-daemon -p /var/run/xe-daemon.pid &`
  c. When: _Pre Init_
  d. Enabled: Checked

After you've rebooted your FreeNAS VM, or started the daemon manually, you'll see a FreeBSD icon in your VM list on Xen Orchestra, and you can restart/shutdown the VM properly from the Web UI.

Thanks to @etomm in [this issue](https://github.com/xcp-ng/xcp/issues/172#issuecomment-548181589) for the idea.