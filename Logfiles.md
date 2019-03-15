# XCP-ng Server

Like in other linux/unix systems the logfiles are located in `/var/log`

### General log
`/var/log/daemon.log` 

Output of various running daemons involved in XCP-ng's functioning. Examples: output of `xenopsd` which handles the communication with the VMs, and other executables involved for example in live migration and storage motion, and more...

### XAPI's log
`/var/log/xensource.log`

Contains the output of the XAPI toolstack.

### Storage related (eg. coalescing snapshots)
`/var/log/SMlog`

### Kernel messages
`/var/log/kern.log`

All kernel logs since last boot: type `dmesg`.

### Installation logs and debug information
`/var/log/installer/`

The main log file is `/var/log/installer/install-log`

# XCP-ng Center

You can display the logfiles via menu `Help` -> `View XCP-ng Center Log Files`.

The logfiles are located in `C:\Users\<user>\AppData\Roaming\XCP-ng\XCP-ng Center\logs`.

# Windows VM

### (PV-)Driver install log
`C:\Windows\INF\setupapi.dev.log`