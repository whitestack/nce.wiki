## Install lm_sensors

**_Warning: Installing applications on dom0 is generally not considered safe in production_**

To install lm_sensors, use the following command:

`yum --enablerepo=base install lm_sensors`

**Detect sensors:**

In order to display any output, lm_sensors need to detect on-die sensors-
To do this, type the following command, and follow the on screen guide:

`sensors-detect`

**Display temperatures:**

After running the detection routine, you can display sensor output by typing the command:

`sensors`

[More about lm_sensors](https://wiki.archlinux.org/index.php/lm_sensors)

