The client (webpage) communicates with lw.comm-server through websockets.  
Multiple clients can connect to the same server at the same time, but the server can only connect one machine at a time via USB, Serial, Telnet or WebSocket (ESP8266).

Websocket communication is asynchonous, which means client sends command to server and gets the response (if any) back via websocket event.

Commands from client to server:
* firstLoad - Get initial config data
* getInterfaces - Get list of supported interfaces
* getPorts - Get list of available serial ports
* getConnectStatus - Get the actual interface status (status & serial port+baudrate or ip:port)
* getFirmware - Get connected firmware and version
* connectTo - Connect to the machine via the given params
* runJob - Send gcode file to server and then run the code
* runCommand - Send one line of gcode to execute
* feedOverride - Increase/decrease actual feed
* spindleOverride - Increase/decrease actual spindle speed / laser power
* laserTest - Switch laser on (permanent or for given time)
* jog - Execute jog move
* pause - Pause running job
* unpause - Resume from pause
* stop- Stop running job/command immediately
* clearAlarm - Clear controller alarm
* closePort - Close machine connection

Events from server to client:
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
* data - Deliver data response from machine controller (ex: position data...)
* feedOverride - Actual feed override value
* spindleOverride - Actual spindle / laser override value
* laserTest - Laser Test status (0 or power)
* runStatus - Actual running status (run, hold, idle)
* qCount - Actual lines in queue (on the server)

More details will follow.
