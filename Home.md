**lw.comm-server** is the unified communications server for LaserWeb. It is the gateway between the machnine and the frontend and cares about all different interfaces & firmware specific protocols.

The clients doesn't have to care about the machine controller and firmware (as far as possible).

lw.comm-server is based on nodejs 6.x

## Communication structure
![Communication diagram](https://cloud.githubusercontent.com/assets/5457949/21324280/5f98ba8c-c621-11e6-978d-2691500f1cbf.png)

The frontend communicates with the server over websockets. Details about the API can be found in the wiki. 
The server supports several interfaces to communicate with machines.

## Supported interfaces

### Implemented:
* Serial over **USB**
* Websocket to **ESP8266** (as WLAN to serial gateway)

### Planned:
* **Telnet** over Network (for Smoothieware olny)

## Supported firmwares
* Grbl (actual version)
* Smoothieware (actual version of firmware-cnc.bin)
* TinyG (actual version)