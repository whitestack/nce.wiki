Sometimes you need to add route to a XCP-ng network. It can be done manually with a `ip route add 10.88.0.0/14 via 10.88.113.193` (for example). But it won't be persistent after reboot.

To do this, first create your network as usual. If you already have this network created previously, just get its UUID with a `xe network-list`. Then edit this network to add a `static-routes` key with a value of `<network>/<netmask>/gateway IP>`. For example, our previous `ip route add 10.88.0.0/14 via 10.88.113.193` will be translated into:

```
xe network-param-set uuid=<network UUID> other-config:static-routes=10.88.0.0/14/10.88.113.193
```

A XAPI restart is needed.

You can check the result with a `route -n` after a reboot and see the route is now present.