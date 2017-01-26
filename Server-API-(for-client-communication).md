The client (webpage) communicates with lw.comm-server through websockets.  
Multiple clients can connect to the same server at the same time, but the server can only connect one machine at a time via USB, Serial, Telnet or WebSocket (ESP8266).

Commands from client to server:
* firstLoad - Get initial config data
* getFirmware - Get connected firmware and version
* refreshPorts - Get list of available serial ports
* connectTo - Connect to the machine via the given params
* runGcode - Send gcode file to server and then run the code
* serialSend - Manual run one line of gcode
* feedOverride - Increase/decrease actual feed
* spindleOverride - Increase/decrease actual spindle speed / laser power
* laserTest - Switch laser on (permanent or for given time)
* pause - Pause running job
* unpause - Resume from pause
* stop- Stop running job/command immediately
* clearAlarm - Clear controller alarm
* closePort - Close machine connection

Commands from server to client:
* config - Config file from server
* ports - List of available USB/Serial ports
* connectStatus - Actual connection status
* data - Deliver data response from machine controller (ex: position data...)
* feedOverride - Actual feed override value
* spindleOverride - Actual spindle / laser override value
* qCount - Actual lines in queue (on the server)

More details will follow.
