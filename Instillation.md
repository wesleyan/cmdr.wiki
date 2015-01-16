TO INSTALL ON OSX:

git clone this repository
bundle install in directory
brew install couchdb
brew install rabbit-mq
vim ~/.bash_profile

add:
PATH=$PATH:/usr/local/sbin

in a new tab, run
sudo couchdb
in a new tab, run
sudo rabbitmq-server

replicate an existing cmdr couch db
change mac address to your mac address


at cmdr root:
cd security_scripts
ruby encrypt.rb
input a username + password for couchdb
cd ../bin
./cmdr
