1. Insert 32 GB USB into drive.
1. Hold F2 on boot to boot into the USB drive.  The BIOS options page will appear.  If you get the message about load previous values you can select yes or no, it doesn't matter.  Then go to the boot menu and select the 3rd boot device, it should be called `hp 1.0` or something similar.
1. While booting, you will have to press `s` to skip mounting when the error about the swap drive appears.
1. After cmdr starts, press `CTRL+ALT+F1` to get to the login screen.
1. Login with user `cmdr` and the password.
1. Run `sudo dd if=/dev/sdb of=/dev/sda`.  This will take about 40 minutes.
1. After the command finishes, restart the box and remove the USB drive.
1. Run `ifconfig`, if you see an ethernet device (i.e. `eth0`), continue at the next step, otherwise run `ifconfig -a` and note the number next to the eth device, you should see either `eth0` or `eth1`.  Run `sudo vim /etc/network/interfaces` and replace the name of the eth device with the correct one.
1. Run `sudo ifconfig ethX up` where `ethX` is the ethernet device you found.
1. Run `sudo vim /etc/couchdb/default.ini` and delete line 16 that mentions `/var/run/couchdb/couch.uri`.
1. Set the hostname and inventory the device like described in https://github.com/wesleyan/cmdr/wiki/Deploying-a-new-cmdr-controller.
1. Run `sudo start couchdb` and then change the MAC Address of the room by going to the CouchDB room and changing it to that of the ethernet device.
1. Reboot and you're set.