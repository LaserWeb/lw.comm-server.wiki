To configure some parameters of lw.comm-server, you can place an .env file into the installation folder. The filename MUST be `.env` only, without any prefix or extention!

The following params are available:
* WEB_PORT (the port for the webserver and websocket API)
* VERBOSE_LEVEL (debug messages in console, 0 is minimum and 3 is maximum)
* LOG_LEVEL (debug messages to log file, 0 is off and 3 is maximum)
* RESET_ON_CONNECT (should we send a reset command to the controller on each connect, 0 or 1)
* DRO_DECIMALS (how many decimal digits should the DRO show)
* FIRMWARE_WAIT_TIME (max total wait time for a firmware string after connect)
* GRBL_WAIT_TIME (how long should we wait for the grbl welcome message)
* SMOOTHIE_WAIT_TIME (how long should we wait for the smoothieware firmware string)
* TINYG_WAIT_TIME (how long should we wait for the tinyg firmware string)

Example (with defaults):

    WEB_PORT=8000
    VERBOSE_LEVEL=1
    LOG_LEVEL=0
    RESET_ON_CONNECT=0
    DRO_DECIMALS=2
    FIRMWARE_WAIT_TIME=10
    GRBL_WAIT_TIME=1
    SMOOTHIE_WAIT_TIME=1
    TINYG_WAIT_TIME=1

(all times are in seconds)