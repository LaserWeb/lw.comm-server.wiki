The client (webpage) communicates with lw.comm-server through websockets.  
Multiple clients could connect to the same server at the same time, but the server can only connect one machine (via USB, Serial, Telnet or ESP8266).

Commands from client to server:
* firstLoad
* getFirmware
* refreshPorts
* connectTo
* runGcode
* serialSend
* feedOverride
* spindleOverride
* laserTest
* pause
* unpause
* stop
* clearAlarm
* closePort

Commands from server to client:
* config
* ports
* connectStatus
* data
* feedOverride
* spindleOverride
* qCount

More details will follow.
