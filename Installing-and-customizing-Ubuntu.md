#Installing Ubuntu

*Note: this guide was recently converted to markdown from textile, and some errors may have been inadvertently added. Please correct these errors as you find them.*

If you encounter issues with this section, please check [[Debugging]]

Download Ubuntu Server 10.04 (x86_64): http://releases.ubuntu.com/lucid/ubuntu-10.04-server-amd64.iso

Write it to your preferred media (CD/DVD/flash drive)

Install as normal, creating one user (name: "roomtrol", password: labuser password). Select no automatic updates when prompted. On the package selection screen, choose only OpenSSH and continue with install. When prompted, install grub2 to the usb stick. Remove the installation media and let the computer reboot.

#Customizing install

When the computer boots up, log into the account created earlier. Run
	
	$ sudo apt-get update
	$ sudo apt-get dist-upgrade

Install needed packages:

	$ sudo apt-get install couchdb xorg xorg-dev libusb-dev build-essential pkg-config python-software-properties xdg-utils python-xlib python-imaging libxslt1.1 rabbitmq-server git-core curl daemontools awesome

For graphics drivers, do `nvidia-current` or `xorg-driver-fglrx` for nvidia and ATI respectively.

###Install RVM (ruby version manager)

Ubuntu's ruby 1.9 packages seem pretty broken, so we're going to use the excellent ruby version manager instead. RVM is an awesome bundle of scripts that makes managing multiple ruby installs painless. Installing it is very easy:

	wget http://bit.ly/rvm-install-system-wide
	chmod +x install-system-wide
	sudo ./install-system-wide

On the installer's advice, we also have to change our .bashrc file (~/.bashrc). Change 

	[ -z "$PS1" ] && return

near the top to

	if [ -n "$PS1" ] ; then

and add an extra `fi` on its own line at the end.

It also seems we need to add the following at the bottom of the .bashrc file after the above added 	`fi` statement:

	# RVM
	[[ -s "/usr/local/lib/rvm" ]] && . "/usr/local/lib/rvm"  # This loads RVM into a shell session.

To check that RVM is installed correctly type `rvm | head -n1` which should output `rvm is a function`. If you don't see this output you probably have a problem. Troubleshoot it!

First we need to install libopenssl-ruby: 
	
	$ sudo rvm package install openssl

This will take a while on our poor atoms, so find a good book. When that's done, we need to actually install a ruby. We'll be using ruby 1.9.2, since that fixes a bunch of issues, particularly those related to performance, in earlier releases of the 1.9 branch. To do so, simply run 

	$ sudo rvm install 1.9.2 -C --with-openssl-dir=/usr/local/rvm/usr
	
and wait while rvm downloads and compiles it. This will also take a while. I hope that book is engrossing. In any case I had to do this like four times to get the OpenSSL thing right, so you're not in much of a position to complain.

Anyways...

###Fix grub

Edit /etc/grub.d/00_header, and comment out lines such that the bottom looks like this:

	cat << EOF
	#if [ \${recordfail} = 1 ]; then
	#  set timeout=-1
	#else
		set timeout=${GRUB_TIMEOUT}
	#fi
	EOF

Then run `sudo update-grub`

###Add init files

Save the following as /etc/init/X.conf (remove the spaces around 06):
	
	description     "X11"

	start on (filesystem
	      and started hal)
	stop on runlevel [ 06 ]
	respawn

	exec startx /usr/lib/X11/xinit/xinitrc

###Make DisplayLink devices work

To make DisplayLink devices (like the MIMO-720S/F we're currently using) work, we need two things: udlfb and the xorg displaylink driver.

Run the following commands to pull udlfb from it's git repo and compile/install:

	git clone http://git.plugable.com/webdav/udlfb
	cd udlfb
	make && sudo make install && sudo depmod -a
	cd ..
	rm -rf udlfb

Installing the displaylink driver is much easier, as it is in Lucid's repositories.

	sudo apt-get install xserver-xorg-video-displaylink

###Configurating Xorg

Copy the following to /etc/X11/xorg.conf, be mindful that the lines containing /dev/fb1 and /dev/input/event5 could change on a system-to-system basis:

	Section "Files"
	        ModulePath   "/usr/lib/xorg/modules"
	        ModulePath   "/usr/local/lib/xorg/modules"
	        FontPath     "/usr/share/fonts/X11/misc"
	        FontPath     "/usr/share/fonts/X11/cyrillic"
	        FontPath     "/usr/share/fonts/X11/100dpi/:unscaled"
	        FontPath     "/usr/share/fonts/X11/75dpi/:unscaled"
	        FontPath     "/usr/share/fonts/X11/Type1"
	        FontPath     "/usr/share/fonts/X11/100dpi"
	        FontPath     "/usr/share/fonts/X11/75dpi"
	        FontPath     "/var/lib/defoma/x-ttcidfont-conf.d/dirs/TrueType"
	EndSection

	Section "Module"
	        Load  "glx"
	EndSection

	Section "InputDevice"
	        Identifier  "Keyboard0"
	        Driver      "kbd"
	EndSection

	Section "InputDevice"
	        Identifier "dummy"
	        Driver "void"
	        Option "Device" "/dev/input/mice"
	EndSection

	Section "InputDevice"
	        Identifier "touchscreen"
	        Driver "evdev"
	        Option "Device" "/dev/input/event5"
	        Option "DeviceName" "touchscreen"
	        Option "ReportingMode" "Raw"
	        Option "SendCoreEvents" "On"
	        Option "Calibrate" "1"
	        Option "InvertX" "true"
	        Option "InvertY" "true"
	EndSection

	Section "Device"
	        Identifier      "DisplayLinkDevice"
	        Driver          "displaylink"
	        Option          "fbdev" "/dev/fb1"
	EndSection

	Section "Screen"
	        Identifier      "screen0"
	        Device          "DisplayLinkDevice"
	        Monitor         "monitor0"
	        SubSection "Display"
	                Depth 24
	                Modes "800x480"
	        EndSubSection
	EndSection

	Section "Monitor"
	        Identifier "monitor0"
	EndSection

	Section "ServerLayout"
	        Identifier "Default Layout"
	        Screen "screen0"
	        InputDevice "touchscreen" "CorePointer"
	        InputDevice "dummy"
	EndSection



###(ANTIQUATED: Only necessary for iMo 7" Pivot touchscreens from our pilot systems) Fix touchscreen orientation

Edit /usr/share/hal/fdi/policy/20thirdparty/50-eGalax.fdi and add this line

	<merge key="input.x11_options.swapx" type="string">1</merge>

Also change "longtouched_action" to "down" and "longtouchtimer" to 30.

###Install Chrome

	$ sudo apt-get install libgconf2-4
	$ sudo wget http://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
	$ sudo dpkg -i google-chrome-stable_current_amd64.deb

###Install awesome

awesome is a highly configurable tiling window manager written in Lua. It should have been installed through apt-get with the needed packages. If it isn't do:

	$ sudo apt-get install awesome

The configuration file of awesome is stored in the user's `~/.config/awesome/rc.lua` file.

In the home directory of roomtrol create this configuration directory:

	$ mkdir ~/.config/awesome/

Create configuration file for awesome named *rc.lua* in this directory and add the following:

	require("awful")
	tags = {}
	tags[1] = awful.tag({ 1 }, 1,  awful.layout.suit.max.fullscreen)
	awful.util.spawn("xsetroot -cursor /usr/share/X11/empty_cursor.xbm /usr/share/X11/empty_cursor.xbm")

###Add the empty cursor bitmap

Download the file "empty_cursor.xbm" from github, and save it as /usr/share/X11/empty_cursor.xbm

###Configure X start up behavior

Save the following as ~/.xinitrc:

	sed -i 's/"exited_cleanly": false/"exited_cleanly": true/' /home/roomtrol/.config/google-chrome/Default/Preferences
	setuidgid roomtrol google-chrome --kiosk http://localhost:4020/tp5 &
	xsetroot -cursor /usr/share/X11/empty_cursor.xbm /usr/share/X11/empty_cursor.xbm
	awesome

You can now start X with `sudo xinit` and you should see Chrome running full screen.

###Install the fonts

Download the fonts.zip file from github and copy it to the computer. Extract to /usr/share/fonts. (Note: you probably need to apt-get install unzip to extract the files).

#Installing Roomtrol

###Installing the daemon

Find the latest gem and download it to the computer. Alternatively, grab the source from this repository and extract.  Run the following commands from within the roomtrol source directory:

	gem build roomtrol.gemspec

(However, at the moment the gem version of couchrest (which we use to communicate with CouchDB) seems to be broken, as it asks for an old version of the json gem which is no longer available. We can get around this by installing the latest version from the git repository. These instructions may become unnecessary at some point in the future.)

Once you have a gem, run:
 
	$ sudo su
	# source /usr/local/lib/rvm
	# rvm 1.9.2
	# git clone git://github.com/couchrest/couchrest.git
	# cd couchrest
	# gem build couchrest.gemspec
	# gem install couchrest-1.0.0.gem
	# gem install roomtrol-X.X.X.gem
	# rvm wrapper 1.9.2 bootup roomtrol #this creates a wrapper script that calls rvm
	# exit

The X's are the current version of the gem you've built. This will take awhile while it installs all the dependencies, but when it's finished everything should be installed.

###Set the daemon to run automatically

Add this to /etc/init/roomtrol-daemon.conf

	description "Roomtrol daemon script"

	expect fork
	respawn

	start on (filesystem
	      and started hal)
	stop on runlevel [06]

	exec bootup_roomtrol

###Set up CouchDB

CouchDB will be installed through apt-get, but you need to start it. This can be done through it's init.d script

	$ sudo /etc/init.d/couchdb start

This should start CouchDB, but let's check anyways:

	roomtrol@roomtrol-fisk412:~$ curl localhost:5984
	{"couchdb":"Welcome","version":"0.10.0"}

If we see the Welcome JSON string then it's running. We need to create a database and and a document. This can be easily done through a GUI. It may possibly be done even more easily through the command line.

####Create a SSH Tunnel to the roomtrol machine with Firefox

Create a SSH Tunnel to the machine, for example, roomtrol@roomtrol-fisk412.class.wesleyan.edu at port 9999 on the localhost.

	$ ssh -ND localhost:9999 roomtrol@roomtrol-fisk412.class.wesleyan.edu

Go into Firefox (or browser of your choice) and change the Network Options to use a SOCKS proxy at localhost:9999.
On Firefox go to *Preferences* -> *Advanced* --> *Network* --> *Settings* and choose *Manual proxy configuration* Fill in the SOCKS Host with *localhost* and the port with *9999*

Then visiting localhost:5984/_utils/ will display CouchDB's Futon Administration Interface.

Choose *Create Database* and name it *rooms*. Then Add a Document, click on the *Source* tab on the right and paste the following:

	{
	   "_id": "_design/roomtrol_web",
	   "language": "javascript",
	   "views": {
	       "building": {
	           "map": "function(doc) {\n\tif(doc.class && doc.class == \"Building\" && doc.attributes && doc.attributes[\"name\"])\n\t{\n\t\temit([doc._id, 0], {name: doc.attributes[\"name\"], guid: doc._id, rooms:[]});\n\t}\n\tif(doc.class && doc.class == \"Room\" && doc.belongs_to)\n\t{\n\t\temit([doc.belongs_to, 1], {guid: doc._id, name: doc.attributes.name, building: doc.belongs_to, devices: [], attributes: doc.attributes});\n\t}\n\tif(doc.device && doc.belongs_to)\n\t{\n\t\t//the [0] in the key makes sure all of the devices are sorted after the other docs\n\t\temit([[0], 2], {\n\t\t\tguid: doc._id, name: doc.attributes.name, room: doc.belongs_to, state_vars: doc.attributes.state_vars\n\t\t});\n\t}\n}"
	       },
	       "sources": {
	           "map": "function(doc) {\n  if(doc.source && doc.belongs_to)\n      emit(doc.belongs_to, doc);\n\n}"
	       },
	       "actions": {
	           "map": "function(doc) {\n  if(doc.action && doc.belongs_to)\n      emit(doc.belongs_to, doc);\n\n}"
	       }
	   },
	   "filters": {
	       "device": "function(doc, req) { if(doc.device)return true; return false; }"
	   }
	}

Be sure to save this document using the *Save Document* button.

###Set up IR transceiver

Add the IguanaWorks source to apt by editing /etc/apt/sources.list.  Add the following:

	deb http://iguanaworks.net/downloads/debian binary-amd64/

And run

	$ sudo apt-get update
	$ sudo apt-get install iguanair

Select none, none when asked. Plug in the IR transceiver and do

	$ sudo /etc/init.d/iguanaIR restart

Now we need to compile our own version of lirc, with support for iguanaIR.

	$ mkdir ~/lirc
	$ cd ~/lirc
	$ sudo apt-get build-dep lirc
	$ sudo apt-get -b source lirc
	$ sudo dpkg -i lirc_0.8.6-0ubuntu2_amd64.deb

Replace /etc/lirc/hardware.conf with the following

	# /etc/lirc/hardware.conf
	#
	#Chosen Remote Control
	REMOTE="None"
	REMOTE_MODULES=""
	REMOTE_DRIVER=""
	REMOTE_DEVICE=""
	REMOTE_LIRCD_CONF=""
	REMOTE_LIRCD_ARGS=""

	#Chosen IR Transmitter
	TRANSMITTER="None"
	TRANSMITTER_MODULES=""
	TRANSMITTER_DRIVER="iguanaIR"
	TRANSMITTER_DEVICE="/dev/iguanaIR/0"
	TRANSMITTER_LIRCD_CONF=""
	TRANSMITTER_LIRCD_ARGS=""

	#Enable lircd
	START_LIRCD="false"

	#Don't start lircmd even if there seems to be a good config file
	#START_LIRCMD="false"

	#Try to load appropriate kernel modules
	LOAD_MODULES="true"

	# Default configuration files for your hardware if any
	LIRCMD_CONF=""

	#Forcing noninteractive reconfiguration
	#If lirc is to be reconfigured by an external application
	#that doesn't have a debconf frontend available, the noninteractive
	#frontend can be invoked and set to parse REMOTE and TRANSMITTER
	#It will then populate all other variables without any user input
	#If you would like to configure lirc via standard methods, be sure
	#to leave this set to "false"
	FORCE_NONINTERACTIVE_RECONFIGURATION="false"
	START_LIRCMD=""
	REMOTE_SOCKET=""
	TRANSMITTER_SOCKET=""

Now, create or download an lircd.conf file, and put it in /etc/lircd.conf. Remove the init scripts that come with lirc by doing `sudo update-rc.d -f lirc remove`, and replace them with an upstart script /etc/init/lirc.conf:

	description "lircd"

	start on (filesystem and started hal)
	stop on runlevel [06]
	expect fork
	respawn

	exec lircd -H iguanaIR -d /dev/iguanaIR/0

Do the same for iguanaIR: `sudo update-rc.d -f iguanaIR remove` and in /etc/init/iguanaIR.conf

	description "iguanaIR"

	start on (filesystem and started hal)
	stop on runlevel [06]
	expect fork
	respawn

	exec igdaemon

##Install touchscreen interface

The touchscreen interface is an HTML5 application which is served by nginx and runs in a full-screen chrome window.

###Set up nginx

Install

	$ sudo apt-get install nginx

Create web directory and permission it appropriately

	$ sudo mkdir /var/www
	$ sudo chown -R roomtrol /var/www
	$ sudo chgrp -R roomtrol /var/www

####Configure nginx

Replace /etc/nginx/sites-enabled/default with the following:

	server {
		listen   80;
		server_name  localhost;

		access_log  /var/log/nginx/localhost.access.log;

		location / {
			root   /var/www;
			index  index.html index.htm;
		}

		location ^~ /rooms/ {
			proxy_pass   http://localhost:5984;
		}

		location ^~ /devices/ {
			proxy_pass   http://localhost:1412;
		}
	}

Replace /etc/nginx/nginx.conf with the following:

	user www-data;
	worker_processes  1;

	error_log  /var/log/nginx/error.log;
	pid        /var/run/nginx.pid;

	events {
	    worker_connections  1024;
	    # multi_accept on;
	}

	http {
	    include       /etc/nginx/mime.types;

	    access_log  /var/log/nginx/access.log;

	    sendfile        on;
	    #tcp_nopush     on;

	    #keepalive_timeout  0;
	    keepalive_timeout  65;
	    tcp_nodelay        on;

	    gzip  on;
	    gzip_disable "MSIE [1-6]\.(?!.*SV1)";

	    include /etc/nginx/conf.d/*.conf;
	    include /etc/nginx/sites-enabled/*;
	}

###Deploy touchscreen code

The code for the touchscreen interface is in the wescontrol-server repository, because it is part of the same sproutcore "application" as the web interface (and they also share a lot of code). To deploy it, we're going to need to check out that repository:

	$ sudo git clone git@github.com:mwylde/roomtrol-server.git
	$ cd roomtrol-server
	$ sudo git submodule init
	$ sudo git submodule update

Next we need to add the controller's address to the list of controllers in the servers.json file located in the roomtrol-server directory. servers.json should look like this:

	{
		"servers": [
			"ozymandias.class.wesleyan.edu"
		],
		"controllers": [
			"wescontrol-509a.class.wesleyan.edu",
			"YOUR_CONTROLLERS_ADDRESS_HERE"
		]
	}

This file needs to be valid json. If it's not, you'll likely get an error when you run the next commands. Now, navigate into your local roomtrol-server directory and run

	$ bundle install # installs all the gems we need to build and deploy the sproutcore app
	$ rake deploy    # deploys the sproutcore app onto *ALL OF THE CONTROLLERS* 

Note that running the second command will redeploy the web interface onto every controller in the list in servers.json, as well as restart all of the X servers to display the new code. This might be jarring for users who are using it. I'll probably add a way to deploy to just a single controller before this becomes a problem, though.

#Don't Panic! Errors and Debugging

###Grub Errors - Grub fails to install

We experienced a grub install error while installing Ubuntu Server which seemed to be caused by a problem in the MBR. The fix was to completely erase all data in the MBR (first 512 bytes on disk) and restart the install process.
The following dd command cleared the mbr. Other options include using sfdisk or fdisk to clear the mbr.

	$ dd if=/dev/zero of=/dev/hda bs=512 count=1