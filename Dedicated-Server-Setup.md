Overthrow can be hosted via the Arma Reforger dedicated server. See the Reforger documentation for the basic setup (including steamcmd if needed):

https://community.bistudio.com/wiki/Arma_Reforger:Server_Hosting

## Example config.json

```
{
    "dedicatedServerId": "",
    "region": "US",
    "passwordAdmin": "changeme",
    "gameHostBindAddress": "<Your IP>",
    "gameHostBindPort": 2001,
    "gameHostRegisterBindAddress": "<Your IP>",
    "gameHostRegisterPort": 2001,
    "game": {
        "name": "Overthrow",
        "scenarioId": "{3DAD390C31623F04}Missions/24_OVT_Eden.conf",
        "playerCountLimit": 64,
        "autoJoinable": true,
        "password": "",
        "visible": true,
        "supportedGameClientTypes": [
            "PLATFORM_PC",
            "PLATFORM_XBL"
        ],
        "gameProperties": {
            "serverMaxViewDistance": 5000,
            "battleEye": false,
            "fastValidation": true
        },
        "mods": [
        	{
			"modId": "59B657D731E2A11D",
			"name": "Overthrow"
		},
		{
			"modId": "59B70A5A19E9B51E",
			"name": "Vergys Custom Clothing"
		}
        ]
    }
}
```
## Save/Load
Autosave will happen every 10 mins, or you can use the "Save" option from Overthrow menu if you are an officer.

To load the save on your dedicated server when it starts, you will need to copy the save from the ".save/sessions" folder into the ".save" folder and add `-loadSaveFile OVT_Campaign_Eden` to the commandline parameters

## Important notes

### gameHostRegisterBindAddress
This MUST be set to your external IP address in order for your server to connect to the bohemia.net backend and provide Overthrow with a unique persistent player ID.

### scenarioId
Make sure to use the exact scenario id shown.

### BattleEye
You can turn this off if you want as Overthrow is PvE only.

### mods
Overthrow and it's dependancies must be listed in the mods section. You are free to add more if you wish, but before reporting bugs please first try it with only Overthrow and it's dependancies.
