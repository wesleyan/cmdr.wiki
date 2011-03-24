These instructions were written using the Opscode Platform (hosted
Chef), but basically the same stuff should apply for running on our
own server.

## Setting up your local machine

The first step is to clone the repository and set up chef locally, on
the machine you're going to deploy from. Note that this is not
necessary if you're not changing the repices at all and you can skip
to deploying to a node.

First you need a USERNAME.pem file and a
ORGANIZATION-validator.pem. I'm not sure where these come from in a
self-install, but in the Platform you just download them from the
website when you create your account. You should also get/generate a
knife.rb file.

Then, clone the chef repository
(http://github/mwylde/roomtrol-chef). Create a .chef directory inside
roomtrol-chef directory, and copy those three files (USERNAME.pem,
ORGANIZATION-validator.pem and knife.rb) into that directory. Update
the cookbooks in the cookbooks/ directory, and then run `knife
cookbook upload --all` inside the directory. If that runs without
issue, everything should be ready to deploy.

## Bootstrapping a node

In order to make a vanilla Ubuntu server install a Roomtrol machine,
we need first to bootstrap Chef. This can easily be done with the
following command: 

    knife bootstrap HOSTNAME --distro ubuntu10.04-gems -x roomtrol --sudo -P PASSWORD

Now, the node should be all set up and ready to be deployed to. Verify
this with the following command:

    knife node list

You should see your new node in that list, though its name may be not
what you expect. That name is the node's fully-qualified domain name
(FQDN) and is how we will identify the node in the following commands.

## Deploying to a node

First, add the roomtrol-controller role to the node. This makes it so
that the node gets all of the recipes associated with being a
controller.

    knife node run_list add NODE_FQDN "role[roomtrol-controller]"

Finally, log into the node via SSH and run the following command
         
    sudo chef-client

And after a (potentially long time) everything should be set up!
