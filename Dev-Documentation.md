Since this plugin does everything server-side (and because CS:GO wasn't meant to be played this way) we have to use a bunch of hacks and weird features to make this mod work.  

Below are a few notes explaining how things have been implemented, in no particular order.  
If something is unclear or the explanation is not detailed enough you can check the [plugin code](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/addons/sourcemod/scripting/quake.sp).

## Custom weapons
In order to have more control of what we can do with the CS:GO weapons, we basically have to strip all the weapons funcitonality and reimplement them ourself as desired.  
We still want the weapon to properly shoot engine bullets, so we can make use of lagcompensation.

### SetTransmit(false)
The weapons are not being transmit to the client that is holding it ([hook_weaponTransmit](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/addons/sourcemod/scripting/quake.sp#L3066)). That means the client is not aware that he has a weapon. This will break client prediction, but give us the following advantages:
- No weapon sounds
- No crosshair
- No bullet decals
- No bullet tracers
- No flickering when setting custom models

The weapon is transmitted to other players aswell as spectators, since we want them to see the model and they do not cause client prediction issues anyways.

### Weapon choice
CTs get a AK-47 and Ts get a M4A4 upon spawning.  
Other weapons, aswell as custom gloves will be stripped.  

I focused on giving them an AR, so the stance looks correct  
and that they get the weapon of the opposing team, so they dont get their weapon skins applied (that would cause issues with the custom models).

### Weapon Models
Worldmodels are changed using [SetEntityModel](https://sm.alliedmods.net/new-api/sdktools_functions/SetEntityModel) on `m_hWeaponWorldModel`.  
Viewmodels are changed using SetEntityModel on the players predicted_viewmodel (`m_hViewModel`), this is done in [setViewModel](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/addons/sourcemod/scripting/quake.sp#L5271)

Weapon animations are set using [setViewmodelSequence](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/addons/sourcemod/scripting/quake.sp#L5229).  
After e.g. playing the firing animation we have to set the sequence back to an idle animation before being able to play the firing animation again.

Most world/viewmodels have a attachment "1" marking the end of the barrel.


Since viewmodel_fov is limited between 54 and 68 and can't be changed or overridden by the server the viewmodels, which were designed for 90-130 fov, look weird and different from quake.  

To work around this restriction all the viewmodels (except gauntlet) have been stretched in the Y-axis.
![Model](https://github.com/1WHISKY/qlgo/assets/14150064/1285fce4-1d6b-4b62-8292-8dc646360406)


Viewmodels also have different skins for the powerups

### Model Attachments

Every player has three invisible prop_dynamics attached to them: 
- wpnAttachmentTarget: &nbsp;&nbsp;&nbsp;&nbsp; parented to the barrel of the weapon worldmodel
- wpnVMTarget: &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;  parented to the barrel of the weapon viewmodel
- wpnAimTarget: &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; teleported to whereever the player shoots

These are mainly used for the beams of the railgun and lightning gun.  
The first two are parented to the barrel of the weapon, the last one is teleported to where the beam ends after shooting.  

We use props for that, so we can use `BeamEntPoint` instead of `BeamPoints`, since `BeamPoints` does not always work properly and this way it looks alot smoother with parented entities.


### Weapon switching

We never change the actual csgo weapon since that would cause a bunch of complications.  
Instead we just change the model and a variable denoting the active weapon ([switchWeapon](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/addons/sourcemod/scripting/quake.sp#L5615)).  

Detecting weapon changes is not easily possible server-side, since the client doesn't send a command (like invprev) but rather the weapon entity he would like to switch to.  

This makes detecting number keys (slot0 - slot9) and mouse wheel (invprev) pretty much impossible.  
Additionally you cant switch csgo weapons at all with hidehud(1).  

We are able to get the number keys (and thus the commands slot0-slot9) regardless by showing a menu to the client with 9 invisible options, which are used to switch weapons ([setupWeaponSelectionPanel](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/addons/sourcemod/scripting/quake.sp#L8254))  

### Shooting
When firing a weapon, two things happen:  
1. A csgo bullet is fired, which we want to not interact with anything since  
2. we fire our own bullet and do our own hitdetection

We want to fire our own bullets so we can accurately trace where the player is aiming without having to mess with spread, recoil, viewpunch, wallbangs etc.  
Also we want to be able to create projectiles, or hitscan weapons with a short range, in which case we do not want to use default csgo bullets.

In order for the csgo bullet to not do anything, the items_game.txt file has been edited to change the range of the ak and m4 to 0.  
This is what the addon "ak47_m4a4_zero_range.vpk" is for. It is a addon so it persists between server updates.   
There is also a failsave preventing normal csgo bullets from causing damage in [hook_onTakeDamage](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/addons/sourcemod/scripting/quake.sp#L3478).

Now you are probably wondering why we don't just block the bullet from firing and do our own checks as deisred.  
The reason is that we want lagcompensation (trust me, the game is terrible without it)   
and the only way to get lagcompensation is to either fire a csgo bullet or to find the offsets to the lagcompensation functions.  

Unfortunately there is no easy way to hook lagcompensation. There is a event `weapon_fire` which we can hook, but that event fires before lagcompensation.  

However we can hook `SDKHook_ShouldCollide` since this happens to be called during lagcompensation.  

So we can note down who shoots and thus who is being lagcompensated in the `weapon_fire` event and once our `SDKHook_ShouldCollide` hook is called, we can run our gun logic and know who shot a weapon. This is done in [event_weaponFire](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/addons/sourcemod/scripting/quake.sp#L2250) and [hook_lagcompShouldCollide](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/addons/sourcemod/scripting/quake.sp#L3289), weapon logic is handled in [onPlayerAttack](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/addons/sourcemod/scripting/quake.sp#L3588)

### Decals
Decals are usually created client-sided and thus we cant properly control them.  
By not transmitting the weapon to the clients they dont create weapon decals.  

We could probably mess with tempents and transmit a CTEDecal, but that way we would have no control over the decal once it is sent.  
Instead we use `env_sprite_oriented` which has a few which offers more flexibility for the cost of being a full blown entity.  

This means that we have to keep track of our decals and delete old ones if there are too many.  
Another downside is that these sprites wont be projected onto world brushes and are kind of free floating unlike proper decals or overlays.  
That means that our decals can extend over edges, especially if they are larger, like from the rocket launcher.  

On the other hand we can freely the modify size and rendercolor of our decals aswell as delete the when desired.

There are three "pools" of custom decals:
- decals_rail for railgun and plasmagun
- decals_lg for lightninggun and shotgun
- decals for everything else

Each pool can hold 50 decals, if 50 decals are present and another one will be created it will replace the oldest decal.  
Railgun and Plasmagun are grouped together since they both fade to black.  
Lightninggun and Shotgun are grouped together as they are both kind of spammy.  

Decals are created in [createDecal](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/addons/sourcemod/scripting/quake.sp#L4035)


### Bullet Effects
Some weapons create a animated impact model.  
These impact models are `prop_dynamic`s with a certain model assigned and skins/opacity adjusted after a certain time passes.  

They only exists for a short time before they kill themselves:  
```c
SetVariantString("OnUser3 !self:Kill::0.3:1")
AcceptEntityInput(prop,"AddOutput")
AcceptEntityInput(prop,"FireUser3")
```
This way we don't have to seperately track them and manually remove them.  
Since we don't track them, we can't limit how many can exist simultaneously.  
This is why we don't create bullet impacts if there are more than 1850 entities present.  

Bullet impacts are created in [createBulletHit](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/addons/sourcemod/scripting/quake.sp#L2413).

## Movement
Ground movement is basically stock csgo movement, but with [GetPlayerMaxSpeed](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/addons/sourcemod/scripting/quake.sp#L8678) set to 320.  

`sv_airaccelerate` is set to 0 so csgo allows you to preserve momentum when bhopping and not interfere with our custom movement.  
If you are not onground we try to mimic q3a movement. This is done in [OnPlayerRunCmd](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/addons/sourcemod/scripting/quake.sp#L1803).

Additionally autobhop is enabled with `sv_autobunnyhopping` and `sv_enablebunnyhopping` set to 1.

## Particles

Particles are stored in `particles/quake.pcf`. These are normal Source engine particles.  
This file mainly includes particles for the damage numbers, but also for explosions and smoke effects.  

For damage numbers there is a particle for each number (0-9), each has a white, pink and red variant.  

The smoke particles for rockets and grenades are created using a `info_particle_system`.  
This way the particles can be parented to the rocket and easily repeated or killed.  

The other particles are sent to the clients using the tempent `EffectDispatch`.  
Sending a tempent is alot cheaper and easier to manage, especially if you want to show the particle to specific clients.  


## Precaching and Downloading Custom Content
All custom assets are being tracked in `maps/info/assets_general.txt`.  
All files listed in there are added to the download table using `AddFileToDownloadsTable(path)`.  
Additionally .mdl and .mp3 files are being precached.  

Maps are automatically downloaded by the clients using fastdl.  
However the assets of the custom maps are not packed with the map and thus have to be downloaded seperately.  
The list of those assets is stored in `maps/info/<mapname>_assets.txt`.  

This is done so assets which are ofthe reused like launchpad textures only have to be downloaded once and only when required.  
Due to a bug in CS:GO the client won't load assets from loose files unless they are reconnected. This is done in [event_clientConnectFull](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/addons/sourcemod/scripting/quake.sp#L2698).




## Scripted Entities
Scripted Entities (SEnt) are basically a wrapper for normal engine entites that allows us to easily handle and modify them.  
Most of them are designed to be spawned dynamically using a csv file per map.  
This way you can spawn persistent items like custom weapons and powerups without recompiling the map.  

On map start the file `maps/info/<mapname>_ents.txt` is read. The structure is as followed:   
```
classname; originX; originY; originZ; anglesX; anglesY; anglesZ; targetname; target; spawnflags; wait; gametype; not_gametype; count; identifier; message
```

These fields are designed to replicate quake entities, so most of the will work with their parameters copied from quake.  
For example setting `spawnflags` to 1 for item pickups will make them suspended in mid air.  
Most fields are optional or defaulting to 0 or "" if left empty.  

If you add custom spawnpoints, the spawnpoints already present on the map will be disabled.  

You can find some examples [here](https://github.com/1WHISKY/qlgo/tree/main/data/custom/csgo/maps/info)

## Client Convars
There is no way to create clientside convars without client modifications.  
This is why we use a small trick to get something similar.  
We can find a unused replicated convar like `ammo_357sig_max` and use [SendConVarValue](https://sm.alliedmods.net/new-api/convars/SendConVarValue) to change the convar for one client only. 
This way the client can't change it using the console, but we can set different values for each client.  

Now what could this be used for?  
We can query these convars in custom materials (vmt) that the client downloaded.  
This can be done using the `ConVar` [material proxy](https://developer.valvesoftware.com/wiki/List_of_material_proxies#Miscellaneous).  

This is how the client can set a custom railgun color without having to create 30 different models.  
This is also how we can easily change the color of the playermodels so that the enemies are always green (or your custom color)  
without having to proxy netprops, which would come with a performance impact and require signature dependencies.

## HUD
The custom hud is being drawn on screen using `r_screenoverlay`.  
It is a [MonitorScreen](https://developer.valvesoftware.com/wiki/MonitorScreen) shader which looks better for screenoverlays and allows us  
to control the crosshair seperately by using `$texture2` and `$frame2`.  

The active weapon is being highlighted in the hud by showing certain frames of the hud texture.  

Text on the hud is displayed using [ShowHudText](https://sm.alliedmods.net/new-api/halflife/ShowHudText).  

Some elements of the default CS:GO hud are being hidden using `m_iHideHUD` ([hook_preThinkPost](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/addons/sourcemod/scripting/quake.sp#L6952)).

## Ledgegrab
In quake aswell as in source you have a "step size".
This step size determines how high of a ledge you can walk up.  
For example a step size of 0 would not allow you to walk up stairs (unless they are clipped).  

This is handled pretty similar in csgo and in quake.  
However it is different if you are in midair.  

In quake if you are midair and fly towards a ledge that is within your step size you will end up "stepping" onto the ledge.  
In csgo you will just hit the wall and fall to the ground.  

This is annoying since this allows you to reach higher ledges in quake without crouch jumping  
and also allows you to jump onto other players, preventing them from blocking you.  

I replicated this effect by basically faking that the client is on the ground whenever he touches a wall.  
This allows them to step onto a ledge if its within their step size.  

We detect if the client touches a wall by checking if their x or y velocity is 0.  
Performance-wise this check is basically free, but only works when bumping into axis-aligned walls or players.

All in all it works pretty reliably.

This is done in [OnPlayerRunCmd](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/addons/sourcemod/scripting/quake.sp#L1859).


## Mapvote
After a match ends you can vote for the next map.  
A map selection of three maps is being shown on screen with screenshots of the map.  
This is done with the "alert" panel that pops up when calling `PrintHintText`, which can be hijacked to display HTML,  
which allows us to use the `<img>` tag.  

The selection is being shown in [showMapVote](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/addons/sourcemod/scripting/quake.sp#L7286).  

To detect which map the client wants to vote for we use the same panel as the [weapon selection](#weapon-switching).  

The plugin tries to show three different maps, if more than three maps are available.  
Also duel only maps are avoided if there are more than 2 players on the server.  

The available maps are being pulled from `maps/info/maplist.txt`.  
In this file you can define available maps, which gamemodes can be played on that map and a maxplayer count.  
[See example](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/maps/info/maplist.txt)

![image](https://github.com/1WHISKY/qlgo/assets/14150064/70519ca0-151c-46e7-a126-54c1394ff5bc)


## Loadingscreen
If you already joined the server you probably noticed the loadingscreen,  
which has scores and other details of the ongoing match on the right side, which is being updated in realtime, aswell as a custom image.  

This is done by abusing the settings that are being displayed on that screen by default.  
One of these options are "Best out of 15 rounds", which is being pulled from `mp_maxrounds`.  

However this convar is not exclusive to numbers, which means that you can set mp_maxrounds to "lol"  
and the joinscreen would say "Best out of lol rounds".  

Turns out we can set this convar to a HTML string and it will properly parse it including fonts and images.  
Ironically the panorama function responsible for this is called "SetProceduralTextThatIPromiseIsLocalizedAndEscaped".  
(dont waste your time trying to exploit this, numerous exploits have been patched and bugbounties claimed)  

We can just check if a client is connecting, and then set the convar for this client only by using [SendConVarValue](https://sm.alliedmods.net/new-api/convars/SendConVarValue).  
This is done [updateMaxRounds](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/addons/sourcemod/scripting/quake.sp#L2029)

![image](https://github.com/1WHISKY/qlgo/assets/14150064/bd9d0bce-cfab-4e4e-90e8-c4c13fc208ec)

## Sounds
Sounds are being played with `EmitAmbientSound` or `EmitSoundToAll`.  
There are a few wrappers in order to properly play sounds to spectators and with the voice announcer selected by the client.  

Some sounds are at the same time in order to make them louder.  

Sounds like countdowns are delayed, which can overflow the sound channel.  
This is why there is a wrapper to queue sounds manually and play them once needed [playReliableSound](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/addons/sourcemod/scripting/quake.sp#L7593).

## Bots
Due to a bug a bot will join the opposite team if a player switches teams.  
I can't find any info on when or why this is happening.  

To mitigate this there is a server convar `qnobots` set to 1 by default, which will kick a bot as soon as it joins.  
There is probably a way to fix this with the bot_quota commands, but i couldn't figure it out.

In general bots work, but their logic is stock csgo logic and not modified in any way.  
This means that they wont go for pickups or switch weapons and assume that they have a ak or m4.  
Also I didn't bother with navmeshes.

Bots are perfectly fine for testing, but dont expect them to be a 1v1 challenge.

## Datastructs
Sourcepawn provides a way to create datastructs, which is a nice way of handling data.  
All enums and datastructs are defined at the top of the script file.  

The following table will show what the structs are use for and where they are populated:


| Struct | Variable | Used for | Populated in | Populated at |
| ------------- | -------------  | ------------- | --------- | --------- |
| SlotData | SD | Data for each player slot | [initPlayerData](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/addons/sourcemod/scripting/quake.sp#L4189) | OnClientPutInServer |
| OnClientPutInServer | WPN | Custom weapon data | [setupWeaponPresets](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/addons/sourcemod/scripting/quake.sp#L7718) | OnPluginStart |
| GamemodePreset | GM | Gamemode settings | [setupGamemodePresets](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/addons/sourcemod/scripting/quake.sp#L7947) | OnPluginStart |
| SEnt | sents, sents_dropped | Storing SEnt data | [setupScriptedEntities](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/addons/sourcemod/scripting/quake.sp#L4376), [spawnItem](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/addons/sourcemod/scripting/quake.sp#L4688) | event_roundStart |
| ItemPreset | IT | Storing data of pickups | [setupItemPresets](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/addons/sourcemod/scripting/quake.sp#L8065) | OnPluginStart |
| ReliableSound | reliableSounds | Queueing sounds | [playReliableSound](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/addons/sourcemod/scripting/quake.sp#L7593) | - |
| Map | MAPS, mapvote | Map properties and mapvote winners | [setupMaps](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/addons/sourcemod/scripting/quake.sp#L7878), [setupMapVote](https://github.com/1WHISKY/qlgo/blob/main/data/custom/csgo/addons/sourcemod/scripting/quake.sp#L7218) | OnPluginStart, GS_INTERMISSION |


## Compiling
The plugin can be compiled with spcomp as usual, all dependencies are shipped with sourcemod (DHooks, SDKHooks etc..).  

I compiled the plugin with -w 213 (ignore tag mismatch warnings) and -w 217 (ignore loose indentation warnings) since these warnings are nonsense.  
So prepare for a shitload of warnings if you don't ignore these.

## Mapping
I automated many parts of the porting process, but with cs2 around the corner I doubt anyone will bother making or porting a map for this mod.  
Therefore I won't bother with documenting the steps required. Let me know if you are interested in such a documentation.

## CS2
Since cs2 is just around the corner I have no motivation for improving this mod, adding gamemodes or porting more maps.  

Obviously this mod isn't compatible with cs2.  
There are currently no modding tools for cs2 and once they come out you would need to write this mod from scratch.  
And even then you would never get a experience similar to this csgo mod, as many csgo features we abuse for  
the already limited clientside access come from decade old engine features, which were designed for other source games.


