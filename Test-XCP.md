> This is a draft page

Do you want to contribute?
Please help us to test new feature and new releases.
For every release it's important to check if everything works correctly on different hardware.
For this reason it's mandatory to check at least some basic functionality.

# Mandatory Test
- verify installation
- verify connectivity with your interfaces
- verify connectivity to Shared Storages
- verify creation a new Linux VM (install guest tools)
- verify creation a new Windows VM (install guest tools)
- verify basic VM functionality (start, reboot, suspend, shutdown)
- verify migration of a VM from an host to another
- verify migration of a VM from an old host to (this) release one
- verify migration of a VM from a newest host to the old one (this test should be fail)
- check your logs for uncommon info or warnings.

# Performance Test (not mandatory)
- compare speed of write/read of disks in the old and in the new release
- compare speed of interfaces in the old and in the new release
