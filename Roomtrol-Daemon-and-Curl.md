# Checking the status of Roomtrol via curl $

The HTTP server that is parsing these HTTP requests lives at: [lib/roomtrol/wescontrol_http.rb]

## Confirming that roomtrol is running ##
One way to check that the roomtrol daemon is running to curl `localhost:1412`

    $ curl localhost:1412/devices
    {"devices":["Extron","dvdplayer","Projector",null]}

## Check status of projector via curl ##
You can check the value of any `state_var` by querying /devices/Projector with the vvalue you want to know about. So, for example, if you want to check if the projector's power field is on (true) send a GET HTTP request:

    curl -XGET localhost:1412/devices/Projector/power

## Turning projector on or off via curl ##
To turn a projector *on* send a `post` request to devices/Projector/power
    curl -XPOST -d '{"value": true}' localhost:1412/devices/Projector/power

To turn a projector *off* send a `post` request to devices/Projector/power
    curl -XPOST -d '{"value": false}' localhost:1412/devices/Projector/power

