#Server configuration

This document will outline the steps neccessary to set up roomtrol server on a linux machine. These instructions were written for CentOS 5.5, but they should work with some modification for other linux distributions (or OS X). Note that much of this guide will change when we move to a more sensible deployment strategy (like capistrano).

##Installing packages

We need some things to start out with:

sudo yum install -y git gcc-c++ patch readline readline-devel zlib zlib-devel libyaml-devel libffi-devel iconv-develle couchdb

##Installing RVM

I highly recommend using RVM (the ruby version manager) instead of trying to use a distro-packaged ruby. Package manager ruby might work, but it's probably not worth the hassle. Installing RVM is simple:

	$ sudo su -
	# wget http://bit.ly/rvm-install-system-wide
	# chmod +x install-system-wide
	# ./install-system-wide

When that's done, we need to actually install a ruby. We'll be using ruby 1.9.2, since that fixes a bunch of issues, particularly those related to performance, in earlier releases of the 1.9 branch. To do so, simply run 
	
	# rvm install 1.9.2

and wait while rvm downloads and compiles it. This will take a while.

##Creating roomtrol user

We don't want to run the server as root, so we're going to create a roomtrol user to run everything under
	
	$ sudo su -
	# useradd roomtrol

##Add deploy public key

In order to deploy code onto the server, you need to add your personal public key to the roomtrol user's .ssh directory. If you don't yet have a personal key pair, on your local machine do:
	
	$ ssh-keygen -t rsa -C "yourname@yourdomain.com"

Make sure to set a strong passphrase for your key. To set up ssh key authentication, copy the ~/.ssh/id_rsa.pub file you just created to the server. I assume that it is located at /home/roomtrol/id_rsa.pub.
	
	$ sudo su roomtrol
	$ mkdir ~/.ssh
	$ 

##Pull down the code

Now that we're authenticated with github, we can use git to download all of the server code.

	$ cd /usr/local
	$ sudo git clone git@github.com:mwylde/roomtrol-server.git
	$ cd roomtrol-server
	$ sudo git submodule init
	$ sudo git submodule update

Now append these lines to /etc/rc.d/rc.local
	
	/usr/local/bin/server start
	
	