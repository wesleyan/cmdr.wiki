Download Ubuntu Server 12.04 LTS 64-bit

Now mount the ISO with the following commands
```shell
    mkdir ubuntu-12.04
    sudo mount -o loop ubuntu-12.04.iso ubuntu-12.04
    chmod -R 777 ubuntu-12.04
```
where ubuntu-12.04.iso is the name of the image file.  Now we need to copy the configuration files so that chef and other dependencies will be pre-installed and so the configuration can occur without the user needing to do anything.

```shell
	mv txt.cfg ubuntu-12.04/isolinux/
	mv preeseed.cfg ubuntu-12.04/preseed/
```
And now it is time to repackage this as an ISO you can burn to disc or flash drive.

```shell
	cd ubuntu-12.04
	mkisofs -D -r -V "ubuntu-auto" -cache-inodes -J -l -b isolinux/isolinux.bin -c isolinux/boot.cat -no-emul-boot -boot-load-size 4 -boot-info-table -o ~/autoinstall.iso .
```

Now, inside your home directory there will be an iso file, autoinstall.iso that you can burn to a USB drive to install the correct OS for Roomtrol automatically.  Now, after burning this image to a flash drive, with whatever of the many unix tools you choose, insert this into the device and install this operating system.

## IF NOT AT WESLEYAN

If you are not at Wesleyan, you will encounter errors at the end, since the script pulls some packages from a Wesleyan server.  If this occurs, you can ignore these errors and manually execute the following commands once the system has started to install Chef version 11.4.2 (it is important you use this version as 11.4.4 will cause errors on the APT package.)

```shell
	wget https://opscode-omnibus-packages.s3.amazonaws.com/ubuntu/11.04/x86_64/chef_11.4.2-1.ubuntu.11.04_amd64.deb
	sudo dpkg -i chef_11.4.2-1.ubuntu.11.04_amd64.deb
	rm chef_11.4.2-1.ubuntu.11.04_amd64.deb
```

Assuming we are not at Wesleyan, it is also necessary to copy over the cookbooks that will be necessary, using scp or some such tool.  After this is done, execute the following to install the proper tools.

```shell
	sudo chef-solo -c client.rb -j roles.json
```

