# General Information
##  What is Project CombinedArms?
Project CombinedArms or PCA for short is a collection of scripts to create simple multiplayer or singleplayer scenarios which are different every time. The system is based on a simple Capture the Point(s) game mode where you as a player have the possibility to attack one or more targets on the map with your friends and with AI. The sense here is that orders are given through the script system which orders both players and bots. It offers the player an immersive gaming experience due to managed logistics, transport and battle form infantry to close air support without the need of Zeus

The basic goal was to build such an operation in the editor with only a few steps. Therefore, PCA requires only a few markers (for now at least 3) on the map and already starts an immersive battle in which units are automatically spawned, transported and commanded. Due to the Script form it can be applied to every map no matter the size, but keep in mind that AI troops consume very much computing power especially on larger scale.

PCA is based on a cycle system that runs repeatedly. Different scripts use different cycles to ensure the independence of the different scripts. In each cycle, many different parameters are considered, and then the commands are given based on the parameters. This ensures that new commands are always given as soon as the previous ones have been completed or aborted. The different squad types are taken into account in the commands. So an infantry squad will always get attack or defense orders, while a transport crew (e.g. a Hemtt transport) will always get transport orders. In multiplayer this is a small problem, because as soon as a respawn is created all players also start at this point and are recognized by the system as infantry. Therefore, there is the option: PCA: change GroupType in the interaction menu so that players can respawn and play as CAS or tanks. To do this, the squad leader of the tank crew must deactivate the automatic commands after spawning, then get into the tank, then change the group type and then activate the commands again.


##  How to install it
[1. setup guide](https://github.com/MisterCreator74/Arma-3-Project-CombinedArms/wiki/1.-setup-guide#11-detailed-setup-instruction)

## How to use it
[2. Ingame use](https://github.com/MisterCreator74/Arma-3-Project-CombinedArms/wiki/2.-Ingame-use)
After the successful installation the script is already activated. There is a variety of settings which can be made at the "mainSettings.sqf" there you also can activate and deactivate different features of PCA.
Before the first startup you need to place at least 3 Markers on the map: Base_Bluefor, Base_Opfor and one City.

After placing all markers you should see the following Notifications in the Chat:

![](https://i.ibb.co/TYqWr5C/Startup-Notification.png)

 
### Cities
Cities are the main objectives in PCA. You can place as many of them as you like but you need at least one. The marker name of the Cities is a bit complicated but it contains several information about the objective. 
Blueprint:
city_Cityname_Size_Status_PrioBlue_PrioOpf

* city: its important to have this string at the first place to make PCA notice and identify it as a city
* Cityname: can be any random string and can contain spaces but no underscores
* Size: can be "big" or "small" determains the objective radius, how many resources are spawned and the priority
* Status: tells the system the start status recommended setting it to "empty" other Possibilities are "BlueC" -> Blufor captured and "OpfC" -> Opfor captured
* PrioBlue: number 1-3 the higher the number the higher the Priority for Blufor defalt " " put only one blank -> System will automatially apply a priority
* PrioOpf: number 1-3 the higher the number the higher the Priority for Blufor default " " put only one blank -> System will automatically apply a priority

example with inserted values:
city_Agios Dionysios_big_empty_ _ 


## What happens on the startup?

after PCA is successfully installed into your main missions folders and all settings are made correctly you can start the mission. When the mission is started PCA takes some seconds ([startup_delay](https://github.com/MisterCreator74/Arma-3-Project-CombinedArms/wiki/Settings)) to initialize. During the initialization phase, some messages are displayed at the bottom left of the sidechat. If errors occur, they will also be displayed there. In addition all markers are being sorted and cities as well as bases are identified by the markers. Then the GroupType system assigns a group type to every squad. After that the order system will start to give orders to every squad. The squadleader is able to decline that orders and also change the grouptype via the interaction menu.

## Different Settings and their usecases:
[find the different settings here](https://github.com/MisterCreator74/Arma-3-Project-CombinedArms/wiki/Settings)


# Functions

* automatic city and base identification trough markers
* automatic group type assignment
* automatic AI spawning and refilling
* automatic order system completely rewritten in V1.1.4 (partly completed) 
* automatic ordering of newly spawned troops (zeus integration) -> you can spawn any type of troops via Zeus and they will be ordered like the others
* automatic skipping of empty groups for server playability (JIP group leaders will also have leader options)
* manual group type changing for each squadleader (Multiplayer ready since V1.1.0 client based)
* manual enabling auto orders for each squadleader (Multiplayer ready since V1.1.1 client based)
* manual order canceling (Multiplayer ready since V1.1.3 client based)
* option to enable capture markers -> show live on the map the city status (black = empty, blue = Blufor captured, red = Opfor captured, green = contested)

## Error Messages
//TBD



# Limitations

since i´m only a hobby programmer i´m not able to do much at this project, so the progress is very little everytime. Furthermore i´m not really good at programming and need hours to fix small erros or to program small functions If you want to help then every help is welcome.

most limitations for now are bugs and not finished or functional code but since i´m programming with arma AI there is a pretty big problem with the number of soldiers on the field. It mainly depends on your hardware what kind of szenario with how many soldiers you pc can run without lagging, so keep in mind to don´t set the max_AI_troops to high.

# What is comming next / what is planned?

* complete rewrite for the infantry order system (ghosting)
* adding the order system for all other classes
* integration for dynamic ressources and corresponding ai actions
* integration for random events
* ?close quater battle system?
* various realism feautures