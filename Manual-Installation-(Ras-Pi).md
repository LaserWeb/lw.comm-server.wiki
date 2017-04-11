Start from a clean Rasbian image, on a Raspberry Pi 2 or 3

Install Node  6.x
```
curl -sL https://deb.nodesource.com/setup_6.x | bash -
apt-get install -y nodejs
```

### Confirm you have the correct Node version
```
npm -v
```
```
node -v
```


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

### Manually start LaserWeb

```
cd /home/pi/lw.comm-server
npm start   
```
