**Update**: in XCP-ng 7.6, no modified version of qemu-dp is provided yet, due to the discussion at https://github.com/xcp-ng-rpms/qemu-dp/issues/5 not being resolved. However work is in progress to understand and build on the storage stack. Help welcome.


***

For the full discussion about Ceph in XCP-ng, see this forum thread: https://xcp-ng.org/forum/topic/4/ceph-on-xcp-ng

Introduced in XCP-ng 7.5, a patched version of the `qemu-dp` package has been pushed to the `extras_testing` repository. It adds RBD support.

This is experimental, use at your own risks!

In order to test it:
* Choose a version of Ceph. Our qemu-dp package has been built against the LTS version 'Luminous', but other versions should work with it.
* Add the yum repository for that version of Ceph on Centos 7
* Install qemu-dp from the `extras_testing` repository: 
  ```
  yum install qemu-dp --enablerepo="xcp-ng-extras_testing*"
  ```

To go back to the base version of qemu-dp: `yum downgrade qemu-dp`

Once installed, note that future updates of `qemu-dp` will get installed from the `base` repository, not from `extras_testing`, unless you activate the `extras_testing` repository for updates. So you will have to run the above `yum install` command again after an update of `qemu-dp`. If you choose to activate the `extras_testing` repository for updates, any package that has an experimental version in `extras_testing` will get installed instead of that of `base`.