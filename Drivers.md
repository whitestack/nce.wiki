A page about drivers and kernel modules that are not kernel built-ins.

Last updated: see page history

## XCP-ng 8.3 (present by default on all installations)
| Package                     | XCP-ng 8.3                     | XCP-ng 8.3 alternate driver       | XS 8 base                      | XS 8 earlyaccess         |
| -                           | -                              | -                                 | -                              | -                        |
| [avago-megaraid-sas](https://github.com/xcp-ng-rpms/avago-megaraid-sas)          | 07.713.01.00+rc1               |                                   | 07.713.01.00+rc1               | -                        |
| [avago-mpt3sas](https://github.com/xcp-ng-rpms/avago-mpt3sas)               | 38.00.00.00-1                  |                                   | 38.00.00.00-1                  | -                        |
| [broadcom-bnxt-en](https://github.com/xcp-ng-rpms/broadcom-bnxt-en)            | 1.10.3_232.0.155.5 (testing: 1.10.3_237.1.20.0-8.1 )           | 1.10.3_232.0.155.5                | 1.10.1_216.1.123.0-1           | 1.10.3_232.0.155.5       |
| [chelsio-cxgb4](https://github.com/xcp-ng-rpms/chelsio-cxgb4)               | 1.0.1-4                        |                                   | 1.0.1-4                        |                          |
| [cisco-enic](https://github.com/xcp-ng-rpms/cisco-enic)                  | 4.5.0.7                        | 4.4.0.1-1                         | 4.2.0.26-1                     | 4.5.0.7-1                |
| [cisco-fnic](https://github.com/xcp-ng-rpms/cisco-fnic)                  | 2.0.0.90                       | 2.0.0.89-1                        | 2.0.0.85-1                     | 2.0.0.90-1               |
| [emulex-lpfc](https://github.com/xcp-ng-rpms/emulex-lpfc)                 | 12.0.0.10-3                    |                                   | 12.0.0.10-3                    |                          |
| [intel-e1000e](https://github.com/xcp-ng-rpms/intel-e1000e)                | 5.10.179-2                     | 3.8.7-1                           | 3.8.7-2                        |                          |
| [intel-fm10k](https://github.com/xcp-ng-rpms/intel-fm10k)                 | 0.26.1-3                       |                                   | 0.26.1-3                       |                          |
| [intel-i40e](https://github.com/xcp-ng-rpms/intel-i40e)                  | 2.25.11-2 (testing:  2.25.11-4)                     | 2.26.8-1                          | 2.9.21-3                       | 2.25.11-2                |
| [intel-ice](https://github.com/xcp-ng-rpms/intel-ice)                   | 1.15.5-2                       | 1.17.2-1                          | 1.6.4-4                        | 1.17.1-2                 |
| [intel-igb](https://github.com/xcp-ng-rpms/intel-igb)                   | 5.13.20-2                      | 5.4.6-2                           | 5.3.5.20-3                     | 5.13.20-2                |
| [intel-igc](https://github.com/xcp-ng-rpms/intel-igc)                   | 5.10.226-2                     | -                                 | -                              | 5.10.214-3               |
| [intel-ixgbe](https://github.com/xcp-ng-rpms/intel-ixgbe)                 | 5.18.6-1 (testing: 6.2.5-1)                      | 5.9.4-2                           | 5.18.6-1                       |                          |
| [microsemi-aacraid](https://github.com/xcp-ng-rpms/microsemi-aacraid)           | 1.2.1.60001-1                  |                                   | 1.2.1.60001-1                  |                          |
| [mellanox-mlnxen](https://github.com/xcp-ng-rpms/mellanox-mlnxen) `mlx5_core` | 5.9_0.5.5.0-2                  | 5.4_1.0.3.0-1                     | 5.4_1.0.3.0-3                  | 5.9_0.5.5.0-3            |
| [microsemi-smartpqi](https://github.com/xcp-ng-rpms/microsemi-smartpqi)          | 2.1.30_031                     | 2.1.28_025                        | 2.1.20_035-1                   | 2.1.30_031               |
| [qlogic-fastlinq](https://github.com/xcp-ng-rpms/qlogic-fastlinq)             | 8.74.0.2-1                     | 8.70.12.0-1                       | 8.55.13.0-1                    | 8.74.0.2-1               |
| [qlogic-netxtreme2](https://github.com/xcp-ng-rpms/qlogic-netxtreme2)           | 7.14.76-2.1                    | 7.15.24-1                         | 7.14.76-2                      |                          |
| [qlogic-qla2xxx](https://github.com/xcp-ng-rpms/qlogic-qla2xxx)              | 10.02.13.00-k-1                | 10.02.11.00-k                     | 10.02.08.01_k-1                | 10.02.13.00_k-1          |
| (built-in) `mlx4_{en,core}` | 4.0 from kernel 4.19.19        |                                   | 4.0 from kernel 4.19.19        | 4.0 from kernel 4.19.19  |
| (built-in) `r8169.ko`       | from kernel 4.19.19            | r8169-module-alt 4.19.128-3       | from kernel 4.19.19            | from kernel 4.19.19      |
| (built-in) `tg3.ko`         | 3.137                          | tg3-module-alt 3.139j             | 3.137                          | 3.137                    |

### Other kernel modules available in XCP-ng 8.3 (not installed by default)
| Package             | Version   |
| -                   | -         |
| [aqc111u-module](https://github.com/xcp-ng-rpms/aqc111u-module)      | 1.3.3.0   |
| [coretemp-module-alt](https://github.com/xcp-ng-rpms/coretemp-module-alt) | 1.0-4     |
| [dell-rbu-module](https://github.com/xcp-ng-rpms/dell-rbu-module)     | 4.19.0+1  |
| ~igc-module~ (deprecated in favour of intel-igc)         | 5.10.200  |
| [mpi3mr-module](https://github.com/xcp-ng-rpms/mpi3mr-module)       | 8.6.1.0.0 |
| [r8125-module](https://github.com/xcp-ng-rpms/r8125-module)        | 9.012.04  |

## XCP-ng 8.2
| Package                     | XCP-ng 8.2                     | XCP-ng 8.2 alternate driver       | XS 8.2                         | XS 8.2 CU1               | XS driver disk                   |
| -                           | -                              | -                                 | -                              | -                        | -                                |
| avago-megaraid-sas          | 07.713.01.00+rc1               |                                   | 07.713.01.00+rc1               | 07.713.01.00+rc1         |                                  |
| avago-mpt3sas               | 33.100.00.01                   | 38.00.00.00                       | 33.100.00.00                   | 33.100.00.01             | 38.00.00.00                      |
| broadcom-bnxt-en            | 1.10.0_216.0.119.1             | **1.10.2_227.0.130.0-1**          | 1.10.0_216.0.119.1             | 1.10.0_216.0.119.1       | 1.10.2_223.0.183.0               |
| chelsio-cxgb4               | 1.0.1                          |                                   | 1.0.1                          | 1.0.1                    |                                  |
| cisco-enic                  | 4.0.0.11                       | 4.5.0.7                           | 3.2.189.0                      | 4.0.0.11                 | 4.5.0.7                          |
| cisco-fnic                  | 2.0.0.59                       | 2.0.0.90                          | 1.6.0.47                       | 2.0.0.59                 | 2.0.0.90                         |
| emulex-lpfc                 | 12.0.0.10                      |                                   | 12.0.0.10                      | 12.0.0.10                |                                  |
| intel-e1000e                | 3.8.4                          | **3.8.7**                         | 3.4.2.1                        | 3.4.2.1                  |                                  |
| intel-fm10k                 | 0.26.1                         |                                   | 0.26.1                         | 0.26.1                   |                                  |
| intel-i40e                  | 2.9.21                         | 2.22.20                           | 2.9.21                         | 2.9.21                   | 2.22.20                          |
| intel-ice                   | 1.6.4                          | 1.11.17.1-4                       |                                | 1.6.4                    | 1.11.17.1                        |
| intel-igb                   | 5.3.5.20                       | **5.4.6**                         | 5.3.5.20                       | 5.3.5.20                 |                                  |
| intel-ixgbe                 | 5.9.4                          | 5.18.6                            | 5.5.2                          | 5.9.4                    | 5.18.6                           |
| microsemi-aacraid           | (built-in) 1.2.1[50877]-custom |                                   | (built-in) 1.2.1[50877]-custom | idem                     | **1.2.1.60001**                  |
| microsemi-smartpqi          | 1.2.10_025                     | 2.1.28_025                        | 1.2.10_025                     | 1.2.10_025               | 2.1.28_025                       |
| qlogic-fastlinq             | 8.37.30.0                      | 8.74.0.2                          | 8.37.30.0                      | 8.37.30.0                | 8.74.0.2                         |
| qlogic-netxtreme2           | 7.14.76+patch                  | 7.15.10                           | 7.14.53                        | 7.14.76                  | 7.15.10                          |
| qlogic-qla2xxx              | 10.01.00.54.80.0_k             | 10.02.11.00-k                     | 10.01.00.54.80.0_k             | 10.01.00.54.80.0_k       | 10.02.11.00-k                    |
| (built-in) `mlx4_{en,core}` | 4.0 from kernel 4.19.19        |                                   | 4.0 from kernel 4.19.19        | 4.0 from kernel 4.19.19  |                                  |
| (built-in) `mlx5_core`      | 5.0 from kernel 4.19.19        | mellanox-mlnxen-alt 5.9_0.5.5.0   | 5.0 from kernel 4.19.19        | 5.0 from kernel 4.19.19  |  mellanox-mlnxen 5.9_0.5.5.0     |
| (built-in) `r8169.ko`       | from kernel 4.19.19            | r8169-module-alt **4.19.128**     | from kernel 4.19.19            | from kernel 4.19.19      |                                  |
| (built-in) `tg3.ko`         | 3.137                          | tg3-module-alt **3.139j**         | 3.137                          | 3.137                    |                                  |

### Other kernel modules available in XCP-ng 8.2
| Package             | Version   |
| -                   | -         |
| aqc111u-module      | 1.3.3.0   |
| coretemp-module-alt | 1.0       |
| dell-rbu-module     | 4.19.0+1  |
| igc-module          | 5.10.150  |
| mpi3mr-module       | 8.6.1.0.0 |
| r8125-module        | 9.010.01  |

## XCP-ng 8.1
| Package             | XCP-ng 8.1         | XCP-ng 8.1 alternate driver           | XS 8.1             | XS driver disk        |
| -                   | -                  | -                                     | -                  | -                     |
| avago-megaraid-sas  | 07.707.50.00-rc1   |                                       | 07.707.50.00-rc1   |                       |
| avago-mpt3sas       | 27.101.00.00       |                                       | 27.101.00.00       |                       |
| broadcom-bnxt-en    | 1.10.0_215.0.154.0 | broadcom-bnxt-en-alt 1.10.0_216.0.119 | 1.10.0_215.0.154.0 | **1.10.1_216.1.123.0**|
| chelsio-cxgb4       | 1.0.1              |                                       | 1.0.1              |                       |
| cisco-enic          | 3.2.189.0          |                                       | 3.2.189.0          | **4.0.0.11**          |
| cisco-fnic          | 1.6.0.47           |                                       | 1.6.0.47           | **2.0.0.59**          |
| emulex-lpfc         | 12.0.0.10          |                                       | 12.0.0.10          |                       |
| intel-e1000e        | **3.8.4**          | intel-e1000e-alt 3.6.0                | 3.4.2.1            |                       |
| intel-fm10k         | 0.26.1             |                                       | 0.26.1             |                       |
| intel-i40e          | 2.9.21             |                                       | 2.9.21             |                       |
| intel-igb           | 5.3.5.20           | intel-igb-alt **5.4.6**               | 5.3.5.20           |                       |
| intel-ixgbe         | 5.5.2              | intel-ixgbe-alt **5.9.4**             | 5.5.2              | **5.9.4**             |
| microsemi-aacraid   | (built-in) 1.2.1[50877]-custom |                           | (built-in) 1.2.1[50877]-custom | **1.2.1.60001** |
| microsemi-smartpqi  | 1.1.4-130          |                                       | 1.1.4-130          | **2.1.16-030**        |
| qlogic-fastlinq     | 8.37.30.0          |                                       | 8.37.30.0          | **8.53.0.3**          |
| qlogic-netxtreme2   | 7.14.53+patch      | qlogic-netxtreme2-alt 7.14.69         | 7.14.53            | **7.14.71.1**         |
| qlogic-qla2xxx      | 10.01.00.54.80.0_k |                                       | 10.01.00.54.80.0_k | **10.01.00.64.80.0_k**|

### Other kernel modules available in XCP-ng 8.1
| Package             | Version  |
| -                   | -        |
| coretemp-module-alt | 1.0      |
| dell-rbu-module     | 4.19.0+1 |
| r8125-module        | 9.003.05 |

## Citrix drivers versions and driver disks
https://support.citrix.com/article/CTX257603
