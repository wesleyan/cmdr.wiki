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

Assuming we are not at Wesleyan, it is also necessary to copy over the cookbooks that will be necessary, using scp or some such tool.  After this is done, execute the following to install the proper tools.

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

## Back To All Instructions
Assuming this completed successfuly, it is necessary to ensure your private workstation is up-to-date and capable of installing Roomtrol.  You need to install RVM, Ruby version 1.9.3, and then execute the following from the roomtrol-daemon directory.  ENSURE that rvm is actually working or there will be errors.  Your system must also have Java JRE installed (most already will) or this will lead to confusing error messages.  It is also important that in this root directory you create a file called 'servers.json', that looks like the following:

{
	"test": [ "ROOMTROL_DEVICE_HOSTNAME" ]
}

``
	rvm use 1.9.3
	gem install bundler
	gem install rake
	rake deploy test
``

Now, all that is left is installing the security keys for Roomtrol.  Execute 'ruby security_scripts/encrypt.rb', which will create a key.yml and credentials.yml file after being supplied the username and password of your choosing.  Then, copy key.yml and credentials.yml to the root directory of roomtrol and to tp6/src/security/ .  A note, if you deviate from the "standard" username and password combination, you must also change the password used by CouchDB.  This change can be made in the file /etc/couchdb/local.ini under the 'admins' section.  Just replace the username=hashed-password section there with your own combination.  After this is all done, simply restart the Roomtrol box and the device should boot directly into Roomtrol.

## Set up RVM/Ruby on your administration machine.

Go to the machine you're planning to administer the new Roomtrol controller from.

First, install RVM:

    curl -L https://get.rvm.io | bash -s stable --ruby=1.9.3 --autolibs=enabled

Install Ruby 1.9.3:

     rvm install 1.9.3

Make sure you are using the newly installed Ruby 1.9.3:

     rvm use 1.9.3

Install gems for deployment:

     gem install rake bundler


## Setting up your local machine



## Deploying roomtrol-daemon

Now that chef-client has run successfully, we have our base system set up. This system the provides all the dependencies(i.e. couchdb, rabbitmq, nginx) that roomtrol-daemon needs to run. However, we have not yet installed Roomtrol itself.

In order to do so, first, clone the roomtrol-daemon repository at imsdev/roomtrol-daemon :

    git clone git@github.com:/imsdev/roomtrol-daemon

For consistency's sake, make sure you've installed the entire bundle of Roomtrol's Ruby dependencies:

    bundle install

Edit servers.json, replacing "roomtrol-dev1.class.wesleyan.edu" with the hostname of whatever controller you are pointing to, i.e. roomtrol-fisk101.class.wesleyan.edu. Servers.json tells our deploy task which machine we're attempting to deploy roomtrol on.

Run the deploy_test rake task, which should zip up roomtrol, transfer it to the machine, unpack it, and attempt to run it for the first time:

     rake deploy_test

Finally, run the deploy_tp rake task, which will transfer the touchscreen web interface to the controller:

     rake deploy_tp 

Plug in a touchscreen to the roomtrol box. X should restart and you should see the "Server disconnect" screen. Roomtrol is installed, but since we haven't configured our CouchDB database yet, it can't yet run.
 
## Configure roomtrol-daemon via CouchDB

Open a web browser, and navigate to the CouchDB web interface at http://roomtrol-ROOMNUM.class.wesleyan.edu:5984/_utils .

Click on "Replicator" on the side panel.  In order to greatly simplify configuration, we're going to replicate the 'rooms' database of an existing Roomtrol controller to our new Roomtrol controller. It can be almost any other box in any room with an AV configuration that's similar to the one to which we're deploying. So, put the address of a source CouchDB rooms database into the left side of the Replicator page, ex. http://login:password@roomtrol-dev1.class.wesleyan.edu:5984/rooms . Make the destination database the local "rooms" database, where login:password are the authentication details for the source database(usually login: 'roomtrol'. Get someone to tell you the password.). Click Replicate.

Go back to the Overview page, and click on "rooms." There should be a bunch of new documents in the Rooms database. Change the view to "by_mac." There should be two mac addresses listed. One is the MAC address of the current box, and the other is the MAC address of the box you replicated from. The document for the current box is an empty configuration that is created by default by roomtrol-daemon when it can't find an existing entry for the MAC address. We want to use the complete configuration we replicated from the other controller as our configuration. So you need to copy the MAC address from the empty configuration into the complete configuration's MAC address field, and delete the empty configuration document. This should be pretty straight-forward using the web interface. Just remember that to edit something on the CouchDB page you have to double click it. Also, remember that you must click both the green checkmark and "Save Document" in order to save changes.

Finally, we need to restart roomtrol-daemon to take account of the changes we made. Log in via SSH to the box and run the following command:

     sudo restart roomtrol-daemon

This will restart roomtrol-daemon, which should be running properly now. In about 10 seconds the touchscreen interface should reconnect to the daemon, and you should be able to use it.

There might be a couple other configuration details to change for a new room. For instance, the URI of the PJLink-compliant or the BluRay players need to be changed to reflect the address of the projector/Blu-Ray player in the new room. All of these documents are editable under the "devices_for_room" view in the CouchDB rooms database.

## Bookkeeping
For roomtrol boxes that go into new rooms, be sure to add the building/room to the list of rooms with roomtrol in it (Found here: https://github.com/imsdev/roomtrol-daemon/wiki/List-of-Rooms-with-Roomtrol) so that we can keep track of all the places where we have roomtrol as it continues to spread across campus.

It is also important to add the box to Zenoss so that we can be alerted if anything happens to fail on the box. This can be done by going to Zenoss, selecting the infrastructure tab, and clicking the add a device button (Looks like a small computer with a plus in the screen). Then fill it out with the following:
* Name or IP: roomtrol-ROOMNUM.class
* Device Class: /Server/Linux/roomtrol
* Location (under "more"): /BUILDING/ROOM

The rest can be left as is.