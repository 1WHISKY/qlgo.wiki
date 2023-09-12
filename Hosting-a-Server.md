# Hosting a Server
This repo comes with a easy way to set up a Server with all the required files and configs.  

The Quake plugin is not designed to be used alongside normal CS:GO gamemodes.  
Unless you know what you are doing, you will not be able to toggle the plugin on or off.  

### Dependencies
- git
- docker
- docker-compose

### Setup
Download the required files and install the CS:GO server  

```bash
git clone https://github.com/1WHISKY/qlgo.git
cd qlgo
chmod +x start.sh
./start.sh
```

The script will download and install a CS:GO server, you can watch the progress by running `docker-compose logs -f`  
Once everything is installed and running you can put your server token in the docker-compose.yml file.  

Afterwards you can run `./start.sh` again to install the Quake plugin and restart the server.  
The server will auto-update and auto-restart unless you stopped it using `docker-compose down` while being in the qlgo directory


### Manual Installation
You can manually install the server and plugin if desired by following the instructions below.

Install a CS:GO server with metamod and sourcemod as usual and copy the files from data/custom into the server directory.  
Download the fastdl files and also copy them to the server directory (see start.sh)  
For more info on installing a CS:GO server see [the wiki](https://developer.valvesoftware.com/wiki/Counter-Strike:_Global_Offensive/Dedicated_Servers)

# Server Commands
These commands are only executable from the server (e.g. rcon)

| Command  | Info | Example |
| ------------- | ------------- | --------- |
| qallready |  force everyone to ready up  | `qallready` |
| qmap <map> <mode> |  change map and gamemode  | `qmap campgrounds ffa` `qmap elder duel` |
| qpsec <id> | move a player to spectators (ommit id for list)  | `qspec 1` |
| qnobots <bool> |  prevent bots from joining the game  | `qnobots 1` |
