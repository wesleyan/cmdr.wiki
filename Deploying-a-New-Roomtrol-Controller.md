## Preparing the Asus Net Top Box

1. Plug the box into the wall, a VGA or DVI monitor, a keyboard, and the network. 
2. Plug the USB Ubuntu 12.04 stick into the Roomtrol box's back USB port. Power on the machine.
3. The USB stick setup program usually proceeds through an entire installation of Ubuntu Server without asking any questions. If it does ask a question just hit yes or continue so that it can proceed.
4. When it restarts after finishing, you should be sitting at a Ubuntu login prompt. Log in using username 'roomtrol' and the labuser password.

## Add the Asus Box to the Hardware Inventory 

So that Wesleyan's DHCP server assigns it the same IP/hostname assigned to it every time, we need to add the Asus box to the hardware inventory.

1) Generate and print out an inventory bar code for the Asus box using the bar code printer in the IMS office. Note the number of the unique bar code, beginning with "EQP".]

2) Having logged into the roomtrol account, type 'ifconfig eth0' at the bash shell prompt. This will tell you the IP address that was initially assigned to the box. It will also tell you the HWaddr(MAC address) of the box's ethernet controller. NOTE: Do not shut down the box or restart before completing the rest of these hardware inventory steps. This could cause you to lose this IP.

3) Make sure you have hardware inventory access in your portfolio.

4) More or less using an existing Roomtrol hardware inventory record as a guide, add a new hardware inventory record with the assigned IP/HWAddr/Bar code that you retrieved in steps 1 and 2. When you get to the 'Machine name" field, use the naming convention: roomtrol-ROOMNUM. Make sure you are in the 'class' subdomain. Thus, the final hostname will be roomtrol-ROOMNUM.class.wesleyan.edu, where ROOMNUM is the building name/room number, i.e. fisk101.


## Change the hostname of the box to reflect inventory hostname:

You need to go into /etc/hosts and change the following line:

       127.0.1.1	ubuntu.wesleyan.edu	ubuntu

to read:

       127.0.1.1	roomtrol-ROOMNUM.class.wesleyan.edu	roomtrol-ROOMNUM

You also need to change /etc/hostname to read:

        roomtrol-ROOMNUM

Restart the box to make these changes take effect.

## IF NOT AT WESLEYAN
If you are not at Wesleyan, you will encounter errors at the end of OS installation, since the script pulls some packages from a Wesleyan server.  If this occurs, you can ignore these errors and manually execute the following commands once the system has started to install Chef version 11.4.2 (it is important you use this version as 11.4.4 will cause errors on the APT package.)

```shell
	wget https://opscode-omnibus-packages.s3.amazonaws.com/ubuntu/11.04/x86_64/chef_11.4.2-1.ubuntu.11.04_amd64.deb
	sudo dpkg -i chef_11.4.2-1.ubuntu.11.04_amd64.deb
	rm chef_11.4.2-1.ubuntu.11.04_amd64.deb
```

Assuming we are not at Wesleyan, it is also necessary to copy over the cookbooks that will be necessary, using scp or some such tool.  After this is done, execute the following from the root directory of the chef-cookbooks to install the proper tools.

```
	sudo chef-solo -j roles.json
```

Where roles.json looks like the following

```json
{
  "run_list": [  "recipe[apt]",
          "recipe[sudo]",
          "recipe[xorg::roomtrol]",
          "recipe[erlang]",
          "recipe[rabbitmq::roomtrol]",
          "recipe[couchdb]",
          "recipe[roomtrol-randoms::roomtrol]",
          "recipe[nginx::roomtrol]",
          "recipe[rvm::roomtrol]" ]
  "default_attributes": {
    "authorization": {
      "sudo": {
        "users": ["roomtrol"],
        "passwordless": true
      }
    },
    "rvm": {
      "global_gems": [ { "name": "bundler" },  { "name": "rake", "version": "0.9.2" } ]
    }
  }
}
```

## All Instructions: From Your Workstation
It is also important that in this root directory you create a file called 'servers.json', that looks like the following:
```json
{
	"test": [ "ROOMTROL_DEVICE_HOSTNAME" ]
}
```

It is now necessary to ensure your private workstation is up-to-date and capable of installing Roomtrol.  You must also have the Java JRE installed (most systems have this by default) or you will get cryptic error messages.  Execute the following from your workstation:
```shell
curl -L https://get.rvm.io | bash -s stable --ruby=1.9.3 --autolibs=enabled
rvm use 1.9.3
gem install rake bundler
bundle install
rake deploy test
rake deploy tp
```

## Finishing Up on the Roomtrol Device

Now, all that is left is installing the security keys for Roomtrol.  Execute ```ruby security_scripts/encrypt.rb```, which will create a key.yml and credentials.yml file after being supplied the username and password of your choosing.  Then, copy key.yml and credentials.yml to the root directory of roomtrol and to tp6/src/security/ .  A note, if you deviate from the "standard" username and password combination, you must also change the password used by CouchDB.  This change can be made in the file /etc/couchdb/local.ini under the 'admins' section.  Just replace the username=hashed-password section there with your own combination.
 
## Configure roomtrol-daemon via CouchDB

In order to greatly simplify configuration, we're going to replicate the 'rooms' database of an existing Roomtrol controller to our new Roomtrol controller. It can be almost any other box in any room with an AV configuration that's similar to the one to which we're deploying. It's easier, faster, and more likely to succeed if replication is done in the command line. Roomtrol must be stopped while replicating, otherwise it will interfere.

Go to the CouchDB web interface at http://roomtrol-ROOMNUM.class.wesleyan.edu:5984/_utils, login as roomtrol, and create a database 'rooms'.

SSH into the box and run these commands, replacing source roomtrol room and target roomtrol room with the codes for the rooms the boxes are in (ie. allb004, fisk101) and password with the roomtrol password.
```
sudo stop roomtrol-daemon

curl -X POST http://roomtrol-[source roomtrol room].class.wesleyan.edu:5984/_replicate  -d '{"source":"http://roomtrol:[password]@roomtrol-[source roomtrol room].class.wesleyan.edu:5984/rooms", "target":"http://roomtrol:[password]@roomtrol-[target roomtrol room].class.wesleyan.edu:5984/rooms"}' -H "Content-Type: application/json"
```
Go back to the CouchDB web interface, and go to the 'rooms' database, which should now be populated. Change the view to "by_mac", and one document should appear, with the MAC address of the Roomtrol box you replicated the database of. Open this document, and change the fields name, mac, and hostname (roomtrol-[room].class) to those matching the new box. A MAC address for the new Roomtrol box can be found by running ```ifconfig``` in the terminal, and looking for the line ```eth0      Link encap:Ethernet  HWaddr xx:xx:xx:xx:xx:xx```. This last part is the MAC address.

Just remember that to edit something on the CouchDB page you have to double click it. Also, remember that you must click both the green checkmark and "Save Document" in order to save changes.

Finally, we need to start roomtrol-daemon to take account of the changes we made. Log in via SSH to the box and run the following command:

     sudo start roomtrol-daemon

This will restart roomtrol-daemon, which should be running properly now. In about 10 seconds the touchscreen interface should reconnect to the daemon, and you should be able to use it.

There might be a couple other configuration details to change for a new room. For instance, the URI of the PJLink-compliant or the BluRay players need to be changed to reflect the address of the projector/Blu-Ray player in the new room. All of these documents are editable under the "devices_for_room" view in the CouchDB rooms database.

## Bookkeeping
For roomtrol boxes that go into new rooms, be sure to add the building/room to the list of rooms with roomtrol in it (Found here: https://github.com/imsdev/roomtrol-daemon/wiki/List-of-Rooms-with-Roomtrol) so that we can keep track of all the places where we have roomtrol as it continues to spread across campus.

It is also important to add the box to Zenoss so that we can be alerted if anything happens to fail on the box. This can be done by going to Zenoss, selecting the infrastructure tab, and clicking the add a device button (Looks like a small computer with a plus in the screen). Then fill it out with the following:
* Name or IP: roomtrol-ROOMNUM.class
* Device Class: /Server/Linux/roomtrol
* Location (under "more"): /BUILDING/ROOM

The rest can be left as is.