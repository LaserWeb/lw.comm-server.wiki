Start from a clean Rasbian image, on a Raspberry Pi 2 or 3

Install Node  6.x
```
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
apt-get install -y nodejs
```

### Confirm you have the correct Node version
```
npm -v
```
NPM version should be >= 3.10.10
```
node -v
```
NodeJS version should be >= 6.9.4

### Install/update git

```
sudo apt-get update
sudo apt-get install git
```

### Download LaserWeb

```
cd /home/pi
git clone https://github.com/LaserWeb/lw.comm-server.git
cd lw.comm-server
npm install
```

### Manually start the server

```
cd /home/pi/lw.comm-server
npm start   
```

### Start the frontend

* Open Chrome (or Chromium) on any PC in your network.
* Open URL `RasPi-IP:8000`  (replace RasPi-IP with the IP of your RasPi)
* Click on Comms tab
* Click on "Server Connection"
* Change Server-IP to `RasPi-IP:8000`  (replace RasPi-IP with the IP of your RasPi)
* Click connect

You should see a green message "Server connected" in the log area (bottom right)