# Setting up Munin #

[Munin] (http://munin-monitoring.org/) is a resource monitoring tool that we use to monitor roomtrol devices.

To setup munin on a client roomtrol device, first install the munin-node package on it:

    sudo apt-get install munin-node

Next, to allow your server to communicate with this client add the following line to `/etc/munin/munin-conf` :

    allow ^129\.133\.127\.152$

where 129.133.127.152 is the ip address of the server you want to view the munin results on.


To confirm that this is setup properly, from the server machine do:

    $ telnet roomtrol-sc509a.class 4949
      Trying 129.133.127.4...
      Connected to roomtrol-sc509a.class.wesleyan.edu.
      Escape character is '^]'.
      # munin node at roomtrol-sc509a.wesleyan.edu

here we see we got a response from munin node, so we have it setup.

* Setup Server *

On the server add the following to `/etc/munin/munin.conf`

    [roomtrol-sc509a]
        address 129.133.127.4
        use_node_name yes

where 129.133.127.4 is the ip addres of the client device.

Then, assuming you already have munin setup on your server and a cron script doing:
    
    sudo -u munin munin-cron

every few minutes you should just be able to visit `www.server.com/munin/` to see the monitoring graphs.

