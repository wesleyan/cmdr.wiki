We use [Vagrant](http://www.vagrantup.com/) to provide a preconfigured development environment for cmdr.

To get started, install the latest version of Vagrant from their website.

Then, download our Vagrantfile to your home directory and rename it:

```
curl -O http://ims.wesleyan.edu/vagrant/cmdr-Vagrantfile
mv cmdr-Vagrantfile Vagrantfile
```

Then, we're going to run a single command that will automatically download our base box from [Vagrant Cloud](https://vagrantcloud.com) and provision it appropriately:

```
vagrant up
```

Now, we'll connect to the box:

```
vagrant ssh
```