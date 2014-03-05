This is the code to generate UUIDs for all of the CouchDB documents. 
To run it, just switch the two instances of roomtrol-dev1 with the desired box.
It will create a new database in couch with UUIDs. Just delete the old rooms database (after
backing it up) and create a new rooms database with the new documents. 
The code can be found [here](https://gist.github.com/bgapinski/9376978).
This removes duplicate ids from cmdr-server so that it doesn't break.