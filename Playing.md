# Playing

The Plugin is designed to work without client modifications.  
In general you can connect to the server and it should just work, however there are a few caveats.  

The gameplay is designed to mimic Quake Live, so if have no experience playing Quake you can take a look at Quake [guides](https://steamcommunity.com/app/282440/guides/)

## Servers

| Command  | Region | Info |
| ------------- | ------------- | --------- |
| `connect 194.36.145.226` | EU | Official Server |

Feel free to open a issue if you want your server added here.

## Resolution and font scaling
If your CS:GO resolution is 1920x1080 or lower you can ignore this section.  

There is a [bug](https://github.com/ValveSoftware/csgo-osx-linux/issues/1360) in CS:GO that causes the font of certain hud elements to be too large.  
This happens if your CS:GO resolution is higher than 1920x1080.  

You can fix this by setting your CS:GO resolution to 1920x1080 or lower and then back to your original resolution (preferrably before joining the server).  

This can be done automatically on startup by adding `-w 1920 -h 1080` to your CS:GO launch options and `mat_setvideomode <width> <height> 0` to your autoexec  

## Weapon Switching
You can switch weapons by pressing the numbers 1-9.  

Unfortunately using the scrollwheel does not work by default, but you can bind `qinvprev` and `qinvnext`.  
Example: `bind mwheelup "invprev;qinvprev"` and `bind mwheeldown "invnext;qinvnext"`  

You can also bind `slot1` to `slot9` to more conveniet buttons or `qslot 1` to `qslot 9` to exclusively affect quake weapons, so you don't switch weapons in normal CS:GO gamemodes.
Example: `bind e "+use;qslot 5"` or `bind c slot8`

Keep in mind to not spam these binds (e.g. by spamming your scrollwheel) or you could be kicked from the server (even when playing normal CS:GO)  

## Preferences
You can press F4 or type !menu in the chat to open a menu where you can adjust settings like FOV and player colors.  
These settings are saved serverside and only affect you.


## Downloading content
Content is automatically downloaded, but the ingame download may be slow and takes a few minutes.  
For custom maps such as campgrounds, the assets required for the map are only downloaded once the map is being loaded.  

To downlaod the content faster aswell as download the assets for every map at once, you can download [this](https://github.com/QLGO/fastdl) repository and copy the files to your CS:GO directory.  

## Commands

Console commands  

| Command  | Info | Example |
| ------------- | ------------- | --------- |
| qslot  |  Change weapon to specified slot  | `bind e "+use;qslot 5"`, `bind x "qslot 7"` |
| qinvprev  | Switch to the previous weapon in your inventory  | `bind mwheelup "invprev;qinvprev"` |
| qinvnext  | Switch to the next weapon in your inventory  | `bind mwheeldown "invnext;qinvnext"`  |
| qlastinv  | Switch to the last weapon you had equipped  | `bind q "lastinv;qlastinv"` |
| autobuy  | Ready up (warmup), usually bound to F3 by default  | `bind f3 autobuy` |
| rebuy  | Open preferences menu (bound to F4 by default)  | `bind f4 rebuy` |
| qgive  | Spawn a Quake item (sv_cheats required)  | `qgive shotgun`, `qgive quad damage`, `qgive invisibility` |
| qfov  | Set FOV  | `qfov 110`, `bind 7 "slot7;qfov 90"` |
| qzoomfov  | Set zoom FOV  | `qzoomfov 60` |
| qcolorenemies  | Set color of enemies | `qcolorenemies 102 255 64` |
| qcolorteamred  | Set color of teammates (red team)  | `qcolorteamred 204 51 51` |
| qcolorteamblue  | Set color of teammates (blue team)  | `qcolorteamblue 0 102 255` |

Chat commands

| Command  | Info | 
| --- | --- |
| !menu  |  Preferences menu  |
| !ready  |  Ready up (warmup)  |
| !bots  |  Kick all bots on the server  |

## Client modifications
sv_pure is enabled by default, so modifying files would get you kicked.  
However some files are whitelisted and can be modified to your liking.  
See the full whitelist [here](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/pure_server_whitelist.txt#L38-L78)
