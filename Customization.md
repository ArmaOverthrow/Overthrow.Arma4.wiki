## Contents 
- [Introduction](#introduction)
- [Questions and guidance](#questions-and-guidance)
- [Setup](#setup)
  * [Copy Overthrow and its dependancies into your workbench folder](#copy-overthrow-and-its-dependancies-into-your-workbench-folder)
  * [Create a new Workbench Project](#create-a-new-workbench-project)
  * [Adapting an existing project](#adapting-an-existing-project)
- [Basic Customization](#basic-customization)
  * [Config/Prefab customization](#config-prefab-customization)
  * [Changing soldier loadouts](#changing-soldier-loadouts)
  * [Creating a new faction](#creating-a-new-faction)
  * [Tweaking other values](#tweaking-other-values)
- [Advanced Customization](#advanced-customization)
  * [Script customization](#script-customization)
  * [Map Customization](#map-customization)
  * [Creating your own mission](#creating-your-own-mission)
  * [Creating a new world from scratch](#creating-a-new-world-from-scratch)
    + [Third-Party maps](#third-party-maps)
    + [Set-up](#set-up)
    + [Configuration](#configuration)

## Introduction
Using the Arma Reforger tools, you can:

- Create your own version of Overthrow with different settings and values
- Change the prices
- Create a compatibility mod that makes another mod work with Overthrow, or sets the prices for the mod's items in stores etc
- Add a new faction that is selectable on game start with a different set of gear, soldiers, flags etc
- Add/Remove/Move bases or towns
- Port Overthrow to a different map
- Change the composition of "prefabs" such as roadblocks or buildings
- Add items that can be placed at houses, FOBs and bases
- Add buildings that can be built at bases/FOBs
- Add jobs
- Change almost anything else about your Overthrow experience

You are free to post your own versions, modifications, compatability patches etc to the Arma Reforger Workshop, and we support anyone to do so via our discord. If your modification becomes popular we may request that we include your changes in the base Overthrow, but this is completely at your discretion. We will not do it without asking you.

## Questions and guidance
Please use the `#reforger-dev` channel on discord to ask about customizing Overthrow. Someone there should be able to help you. If your question is about general editing of Arma Reforger or the use of Arma Reforger tools, you may get more response from the ARMA discord: https://discord.gg/J7V4y5xk

## Setup
First, install "Arma Reforger Tools" from the tools section of your Steam client. You must own the Steam (PC) version of Arma Reforger, it is not possible to create content on Xbox. Make sure the Overthrow mod is also installed into your game and is up to date before continuing.

### Copy Overthrow and its dependancies into your workbench folder
Copy the following folders from your `My Documents\My Games\ArmaReforger\addons` into `My Documents\My Games\ArmaReforgerWorkbench\addons`:

- Overthrow_59B657D731E2A11D
- EnfusionDatabaseFramework_5D6EA74A94173EDF
- EnfusionPersistenceFramework_5D6EBC81EB1842EF
- OLDCARSCivilianClothing_5ED8D02E6CBD7D4E

### Create a new Workbench Project

1. Open the Arma Reforger Tools, in the Enfusion Workbench Launcher click on "Create New"
1. Give the Project a name, location and choose "Overthrow" as a dependancy. Use a name that describes what you want to do in case you want to publish it. ie "Overthrow: `Your server name`" or "Overthrow: Cheaper guns" etc

![Creating a new project](https://i.imgur.com/plLRJTR.png)

### Adapting an existing project

Only do this if you already have a workbench project created. If you created one above you dont need to do this. For an existing project you can add Overthrow as a dependancy

1. Open Workbench > Settings
1. Add `59B657D731E2A11D` as a dependancy, this is the ID of the Overthrow mod in Reforger
1. Restart workbench to load the dependancies

![Adding Overthrow as a dependancy](https://i.imgur.com/Z1K53G1.png)

## Basic Customization
Most of the values you may want to tweak are located in "config" files and prefabs. These are very easy to customize using the "override" feature of Reforger modding. When your mod is active, it will use your "overridden" versions of the files.

### Config/Prefab customization

1. Find the config file or prefab you want to override
1. Right click it, and choose `Override in <your mod>`
1. Make the changes to your override file

### Changing soldier loadouts

If you want to equip the spawned soldiers with specific gear (ie from another mod) then you use the above method to override the soldier prefabs and change their loadout. If the mod comes with it's own soldier/group prefabs you can replace the vanilla ones in the faction configs under `Configs\Faction`

### Creating a new faction

If you want to add a whole new faction to Overthrow that can be selected on game start, its a little more complicated.

1. Create a `FactionName.conf` config file or copy an existing one, make it the type `Faction`. If you are adding a faction from a mod this file may already exist, and you can just use that in step 4 instead of creating one
1. Create a `FactionName_OverthrowData.conf` config file or copy an existing one, make it the type `OVT_Faction`. Make sure it has the same "faction key" as the above config
1. Override the `Prefabs/GameMode/OVT_OverthrowFactionManager` prefab in Overthrow
1. Add both your configs to the faction manager, the "Faction" config goes in the factions section, the "OVT_faction" config goes in the "Overthrow Factions" section
1. If you want your faction to be the default occupying faction when your mod is loaded, you can override `Prefabs\GameMode\OVT_OverthrowGameMode` and set `m_sDefaultOccupyingFaction` to the faction key

For an example of a custom faction you can look at https://github.com/ArmaOverthrow/Overthrow.Arma4.RHS

### Tweaking other values

Most of the values Overthrow uses are in the "Game Mode" prefab located at `Prefabs\GameMode\OVT_OverthrowGameMode`. Override this file and change the values in the various "Manager" components on that prefab.

## Advanced Customization
### Script customization
If you want to customize the code in your Overthrow, you will need to "mod" the scripts.

1. Find the script you want to change
1. Create the same folder structure in your mod, add a "Modded" folder within that folder and put a script there with the same name
1. Use `modded class` at the top of your script and the same name for the class
1. Override the methods you need to and alter their functionality

See the BI wiki for more information on modding classes: https://community.bistudio.com/wiki/Arma_Reforger:Scripting_Modding

### Map Customization
If you want to change the map, add/remove/move bases/towns etc. You will need to create your own "world" that inherits an existing official Overthrow world 

1. In the Workbench, navigate to `Overthrow/Worlds/MP/OVT_Campaign_<Map>.ent` and double click it (The default Reforger map is "Eden")
1. In the world editor that opens, click on File > New World
1. Choose "Sub-scene (of current world)"
1. Go File > Save World As
1. Put the new world into a folder within your project, you should see a folder (ie "MyOverthrow" or whatever you called your project)

You now have your own version of the mission that inherits from Overthrow. If we make any changes to the base world they will be reflected in your version as well. You can now add bases or change the map however you want in your sub-world. 

### Creating your own mission
If you have created a sub-world, you will need to make your world an option from inside the actual game so you can play it outside of the Workbench. To this you create a mission config:

1. Click on your mod folder, or create a "Missions" folder if you want to
1. In the workbench, bottom left, click Create > Config File
1. Use the name `24_OVT_<Map Name>_<Your mod name>`
1. Choose "SCR_MissionHeader" as the base
1. At the top, select your world
1. Enter the other details ie name, add images if you want (see Reforger docs)

You should be able to now see your mission as an option when you open your game and make sure your workbench mod is loaded. If you want to use it on a server or in multiplayer you will need to "Publish" your mod to the Reforger workbench.

### Creating a new world from scratch
#### Third-Party maps

> Note: this section is very incomplete. You need to do a lot more to get Overthrow working on a new map. If you know your way around Reforger Tools then you can take a look at how the default Overthrow map is configured to try and work it out. This section will be completed later.

If you are a map creator who wants to make Overthrow work with your map, we recommend that you do NOT add Overthrow as a dependancy of your map project. Your map should be released with minimal dependancies and you instead create a separate mod called `Overthrow: Your Map Name` which sets both your map and Overthrow as dependancies. Release both separately and link to the Overthrow mission in your map's description if you like.

If you just want to make Overthrow work on your favourite third party map, that's also possible.

#### Set-up

1. Load the map world you want to add Overthrow to
1. Click on File > New World
1. Choose "Sub-scene (of current world)"
1. Go File > Save World As
1. Use the name `OVT_Campaign_<Map Name>`
1. Click on the "Resource Browser" tab at bottom of world editor
1. Navigate to `/Overthrow/Prefabs/GameMode`
1. Drag in the `OVT_OverthrowGameMode` and `OVT_FactionManager` prefabs
1. Search the Resource Browser and add the following prefabs from the base Reforger install if they don't already exist on your map:
  - PerceptionManager
  - PreloadManager
  - RadioManager
  - SCR_CameraManager
  - SCR_AIWorld
  - ScriptedChatEntity
  - LoadoutManager_Base

#### Configuration

1. Click on the SCR_CameraManager and set the options down the bottom "Default view position" and "Default view angles" to choose a beautiful camera position to show before the game starts
1. Click on the LoadoutManager_Base and choose a default player loadout (only the FIA faction is needed, other factions may or may not work) or choose the loadout provided with Overthrow
1. Change any other settings you want to on OVT_OverthrowGameMode and change the available factions if you need in OVT_FactionManager
1. Do all the other stuff that isnt documented here yet (sorry)
