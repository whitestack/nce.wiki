### Step 0: make sure, you DONT use HA on your pool!

:exclamation: Do NOT use this feature on pools with enabled HA :exclamation: 

### Step 1: Enable `auto_poweron` on the pool

`xe pool-param-set uuid=<pool-uuid> other-config:auto_poweron=true`

### Step 2: Enable `auto_poweron` on your VM(s)

* on CLI: `xe vm-param-set uuid=<vm-uuid> other-config:auto_poweron=true`
* in XenOrchestra: `VM` -> Tab `Advanced` -> `Auto power on`
* in XCP-ng Center: VM -> Tab `General` -> Button `Properties` -> Section `BootOptions` -> `Autostart`