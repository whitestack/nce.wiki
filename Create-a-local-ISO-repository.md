On Console

Connect to XCP via ssh
Create Folder for ISOs:

mkdir -p /var/opt/xen/ISO_Store

Create SR with local folder:

xe sr-create name-label=LocalISO type=iso device-config:location=/var/opt/xen/ISO_Store device-config:legacy_mode=true content-type=iso

With XOA


For this guide you will need [Xen Orchestra](https://xen-orchestra.com/#!/xo-features/webinterface) - You can use the pre-built appliance, or use [XO from sources](https://xen-orchestra.com/docs/from_the_sources.html). Once you have Xen Orchestra running and connected to your pool, select the plus icon on the left and click Storage:

![storage-01](https://i.imgur.com/usNk8en.png)

On this new page simply select your host, give the storage a name & description, then select "local" under the ISO SR type:

![storage-02](https://i.imgur.com/mYfJVXO.png)

Now simply enter a path to a directory on your hypervisor you would like to use to store ISOs. Keep in mind the default root partition of dom0 is only 18GB, so if you need to store many ISOs you will need to create a new mount of your own and enter its path here, then click the create button: 

![storage-03](https://i.imgur.com/qbBiWJP.png)


That's it! You now have a local ISO storage repository. Any ISOs you upload to this folder will be usable for VM installation: 

![storage-04](https://i.imgur.com/V72zaZg.png)