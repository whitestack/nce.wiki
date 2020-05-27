Moved from the [[Guest tools]] page for better clarity.

### State of 8.2.2.200-RC1 (and 8.2.2-beta)

| Windows                                                                | PV-Drivers | Management Agent | VSS-Driver | Comment                                | Tested by / at |
| :---                                                                   |   :---:    |   :---:          |   :---:    | :---                                   | :---
| Windows 10 Pro x64<br>(1803, Build 17134.112, German locale)         | Working    | Working          | ? | **Install the latest Windows Updates before installing the Guest Tools!** (https://xcp-ng.org/forum/topic/1690/windows-10-1803-crash-with-installed-guest-tools)| [borzel](https://github.com/borzel), 19.07.2019 |
| Windows 10 Pro x64<br>(1903, Build 18362.207, German locale)         | Working    | Working          | ? | | [borzel](https://github.com/borzel), 30.06.2019 |
| Windows Server 2016 Standard (Desktop)<br>(1607, Build 14393.1884, German locale)| Working    | Working          | ? | | [borzel](https://github.com/borzel), 30.06.2019 |
| Windows Server 2019 Standard (Core)<br>(1903, Build 18362.175, German locale)| Working    | Working          | ? | | [borzel](https://github.com/borzel), 30.06.2019 |
| Windows Server 2012 R2 Standard<br>(English locale)                    | Working | Working      | - | Worked on a Fresh install of the windows VM, installation worked. On another Windows Server 2012 R2 Standard VM, the installation failed despite extensive cleaning of previous drivers. | stormi, 27.05.2020 | 
| Windows XP                                                             |     -      |       -          |    -       | Not Supported                          |


### State of 8.2.1-beta1

| Windows                                                                | PV-Drivers | Management Agent | VSS-Driver | Comment                                | Tested by / at |
| :---                                                                   |   :---:    |   :---:          |   :---:    | :---                                   | :---
| Windows Server 2016<br>(1607, Build 14393.2273, German locale)         | Working    | Working          | ? | https://github.com/xcp-ng/xcp/issues/87 | [borzel](https://github.com/borzel), 19.11.2018 |
| Windows Server 2019 Core<br>(LTSC, Build 10.0.17763.0, French locale)         | Working    | Working          | Probably (VSS state OK) | [Testing results on the forum (Core)](https://xcp-ng.org/forum/topic/636/beta-release-xcp-ng-windows-client-tools-8-2-1-beta1/41) | [ruskofd](https://github.com/ruskofd), 05.05.2019 |
| Windows Server 2019 Desktop Experience<br>(LTSC, Build 10.0.17763.0 French locale)         | Working    | Working          | Probably (VSS state OK) | [Testing results on the forum (Desktop Experience)](https://xcp-ng.org/forum/topic/636/beta-release-xcp-ng-windows-client-tools-8-2-1-beta1/39) | [ruskofd](https://github.com/ruskofd), 04.05.2019 |
| Windows XP                                                             |     -      |       -          |    -       | Not Supported                          |

