**Step 0: make sure, you DON'T use HA on your pool!**

:exclamation: Do NOT use this feature on pools with enabled HA :exclamation: 

TO-DO: explain why? ^^^

### Using Xen Orchestra

Go into "Advanced" tab of the VM view and enable "Auto power on".

> Note: Xen Orchestra will automatically set all the values needed when you enable it.

### Using XCP-ng Center or xe CLI

**Step 1: Enable `auto_poweron` on the pool**

`xe pool-param-set uuid=<pool-uuid> other-config:auto_poweron=true`

**Step 2: Enable `auto_poweron` on your VM(s)**

* on CLI: `xe vm-param-set uuid=<vm-uuid> other-config:auto_poweron=true`
* in XCP-ng Center: VM -> Tab `General` -> Button `Properties` -> Section `BootOptions` -> `Autostart`