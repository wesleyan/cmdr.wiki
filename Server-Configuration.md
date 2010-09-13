###Server configuration

This document will outline the steps neccessary to set up roomtrol server on a linux machine. These instructions were written for CentOS 5.5, but they should work with some modification for other linux distributions (or OS X). Note that much of this guide will change when we move to a more sensible deployment strategy (like capistrano).

##Installing packages

We need some things to start out with:

sudo yum install -y git gcc-c++ patch readline readline-devel zlib zlib-devel libyaml-devel libffi-devel iconv-develle

##Installing RVM

I highly recommend using RVM (the ruby version manager) instead of trying to use a distro-packaged ruby. Package manager ruby might work, but it's probably not worth the hassle. Installing RVM is simple:

	$ sudo su -
	# wget http://bit.ly/rvm-install-system-wide
	# chmod +x install-system-wide
	# ./install-system-wide

When that's done, we need to actually install a ruby. We'll be using ruby 1.9.2, since that fixes a bunch of issues, particularly those related to performance, in earlier releases of the 1.9 branch. To do so, simply run 
	
	# rvm install 1.9.2 -C --with-openssl-dir=/usr/local/rvm/usr` 

and wait while rvm downloads and compiles it. This will take a while.

##Adding machine to github

In order to actually deploy code to a machine, we need to add its public key to github as a deploy key. To do this, navigate to https://github.com/mwylde/roomtrol-server/edit and click "Deploy Keys" and "Add another deploy key." Then, copy in a public key generated on the machine for root (for help generating a key pair, look here: http://help.github.com/linux-key-setup/).

##Pull down the code

Now that we're authenticated with github, we can use git to download all of the server code.

	$ cd /usr/local
	$ sudo git clone git@github.com:mwylde/roomtrol-server.git
	$ cd roomtrol-server
	$ sudo git submodule init
	$ sudo git submodule update

Now append these lines to /etc/rc.d/rc.local
	
	/usr/local/bin/server start
	
	