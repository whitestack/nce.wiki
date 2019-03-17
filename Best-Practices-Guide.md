# RAM Size of Dom0 / Control Domain

* up to 64GB Host RAM -> assign at least 4GB RAM for Dom0 / Control Domain
* 128GB or more Host RAM -> assign at least 8GB RAM for Dom0 / Control Domain

Note: If you use ZFS, assign at least 16GB RAM to avoid swapping. ZFS (in standard configuration) uses half the RAM as cache!
