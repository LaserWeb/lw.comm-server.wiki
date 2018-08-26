The client (webpage) communicates with lw.comm-server through websockets.  
Multiple clients can connect to the same server at the same time, but the server can only connect one machine at a time via USB, Serial, Telnet or WebSocket (ESP8266).

Websocket communication is asynchonous, which means a client sends a command to server and gets the response (if any) back via websocket event.

Right after websocket connection, the client gets a bunch of response events like:
* List of supported interfaces
* List of available serial ports
* Actual port or IP (if connected)
* Actual firmware (if connected)
* Actual connect status (if connected)

## Commands (client -> server)
* firstLoad - Get initial config data
* getInterfaces - Get list of supported interfaces
* getPorts - Get list of available serial ports
* getConnectStatus - Get the actual interface status (status & serial port+baudrate or ip:port)
* getFirmware - Get connected firmware and version
* [getFeatureList](https://github.com/LaserWeb/lw.comm-server/wiki/Firmware-feature-list) - Get a list of firmware supported features
* connectTo(interface, port, [baud]) - Connect to the machine via the given params ([example JS](https://github.com/LaserWeb/LaserWeb4/blob/dev-es6/src/components/com.js#L455))
* runJob - Send gcode file to server and then run the code ([example JS](https://github.com/LaserWeb/LaserWeb4/blob/dev-es6/src/components/com.js#L640))
* runCommand - Send one line of gcode to execute ([example JS](https://github.com/LaserWeb/LaserWeb4/blob/dev-es6/src/components/com.js#L622))
* feedOverride - Increase/decrease actual feed ([example JS](https://github.com/LaserWeb/LaserWeb4/blob/dev-es6/src/components/com.js#L835))
* spindleOverride - Increase/decrease actual spindle speed / laser power ([example JS](https://github.com/LaserWeb/LaserWeb4/blob/dev-es6/src/components/com.js#L848))
* laserTest - Switch laser on (permanent or for given time) ([example JS](https://github.com/LaserWeb/LaserWeb4/blob/dev-es6/src/components/com.js#L796))
* jog - Execute jog move (single axis) ([example JS](https://github.com/LaserWeb/LaserWeb4/blob/dev-es6/src/components/com.js#L809))
* jogTo - Execute jog move (multiple axes together) ([example JS](https://github.com/LaserWeb/LaserWeb4/blob/dev-es6/src/components/com.js#L822))
* home - Execute axis homing (x, y, z or all) ([example JS](https://github.com/LaserWeb/LaserWeb4/blob/dev-es6/src/components/com.js#L770))
* setZero - Zero given axis (x, y, z or all) ([example JS](https://github.com/LaserWeb/LaserWeb4/blob/dev-es6/src/components/com.js#L731))
* gotoZero - Fast move axis to zero (x, y, z or all) ([example JS](https://github.com/LaserWeb/LaserWeb4/blob/dev-es6/src/components/com.js#L744))
* pause - Pause running job ([example JS](https://github.com/LaserWeb/LaserWeb4/blob/dev-es6/src/components/com.js#L662))
* unpause - Resume from pause ([example JS](https://github.com/LaserWeb/LaserWeb4/blob/dev-es6/src/components/com.js#L679))
* stop- Stop running job/command immediately ([example JS](https://github.com/LaserWeb/LaserWeb4/blob/dev-es6/src/components/com.js#L697))
* resetMachine - Reset controler ([example JS](https://github.com/LaserWeb/LaserWeb4/blob/dev-es6/src/components/com.js#L861))
* clearAlarm - Clear controller alarm ([example JS](https://github.com/LaserWeb/LaserWeb4/blob/dev-es6/src/components/com.js#L717))
* closePort - Close machine connection ([example JS](https://github.com/LaserWeb/LaserWeb4/blob/dev-es6/src/components/com.js#L487))
### Planned (not yet implemented):
* lsSD - Get actual SD directory listing
* cdSD - Change active SD directory
* rmSD - Remove file from SD card
* mvSD - Move/rename file
* playSD - Run file from SD card 
* pauseSD - Pause the SD print 
* abortSD - Stops the SD print immediately
* uploadSD - Upload file to SD card
* progressSD - Shows progress of current SD play

## Events (server -> client)
* serverConfig - Config file from server
* interfaces - List of supported interfaces
* activeInterface - The active interface
* ports - List of available USB/Serial ports
* activePort - The active serial port
* activeBaudRate - The active BaudRate
* activeIP - The active IP (incl. :port)
* connectStatus - Actual connection status
* error - Error reported from server
* firmware - Firmware and version of the connected machine
* featureList - List of supportet features
* data - Data response from machine controller (ex: position data, query responses...)
* wpos - Position in work coordinates
* mpos - Position in machine coordinates 
* feedOverride - Actual feed override value
* spindleOverride - Actual spindle / laser override value
* laserTest - Laser Test status (power)
* runStatus - Actual running status (run, hold, idle)
* qCount - Actual lines in queue (on the server)

More details will follow.
