!NOTE! This guide only covers the new JSON config system added in the 1.18+ versions of the mod, older versions are no longer supported!

## Generating and Locating the Config Files

Fog World allows you to set different Fog Options for every biome (including biomes from other mods). This system utilizes JSON.
To get started you need to start Minecraft with Fog World installed once, and get to the main menu, this will generate JSON files for each biome inside the Config/Fogworld/biomes folder in your Minecraft folder. If you add a mod that adds biomes later configs will be generated for it the first time the mod loads.

```bash
.
└── config
    ├── biomesoplenty
    ├── byg
    └── fogworld
        └── biomes
            ├── biomesoplenty
            ├── byg
            └── minecraft
```
Every mod gets it's own folder for the config files, you can see above that Oh The Biomes You'll Go and Biomes O' Plenty have their own folders along with Minecraft. 

## Modifying the Config Files

Each Biomes gets a single JSON file that looks like this:
```json
{
  "fogEnabled": false,
  "fogDensity": 6.0,
  "fogColorRed": 0.0,
  "fogColorGreen": 0.0,
  "fogColorBlue": 0.0,
  "poisonousFogEnabled": false,
  "poisonTicks": 1200,
  "poisonDamage": 1,
  "_comment": "minecraft:plains"
}
```

`fogEnabled` Controls whether or not the Biome should have custom fog or not. false/true

`fogDensity` Sets the Density or amount of fog in the Biome, the lower the value the more close the fog will be to the player. (NOTE, this is a Float value, meaning that the **.** is important!)

`fogColorRed` Sets the Red color value of the Fog, this can be any number between 0 and 254.

`fogColorGreen` Sets the Green color value of the Fog, this can be any number between 0 and 254.

`fogColorBlue` Sets the Blue color value of the Fog, this can be any number between 0 and 254.

`poisonousFogEnabled` Controls whether or not te Biome´s Fog should be poisonous. false/true (This option is dependent on fog being Enabled in the biome.)

`poisonTicks` How many [ticks](https://minecraft.fandom.com/wiki/Tick) should it take before a player is damaged whilst in the biome.

`poisonDamage` How much damage should the fog do per tick. 

`_comment` This field is not read by Fog World, it is just there to indicate what biome you are currently editing the config for.

It is currently not advised to edit these configs while ingame, especially not if your player character is in the biome your are editing, this is likely to causee a full game crash. This might be resolved in a future version of Fog World.

## Global Fog Config
If you want to have the same fog settings for every Biome you can create an all_biomes.json file in the root of the biomes directory like this:
```json
{
  "fogEnabled": true,
  "fogDensity": 6.0,
  "fogColorRed": 128.0,
  "fogColorGreen": 0.0,
  "fogColorBlue": 128.0,
  "poisonousFogEnabled": false,
  "poisonTicks": 1200,
  "poisonDamage": 1,
  "_comment": "fogworld:all_biomes"
}
```
This will make Fog World ignore any other biome configs. 

## Reset the Biome Configs
To reset the config for a specific biome simply delete the JSON file for that biome and start Minecraft, the JSON file will be regenerated without affecting existing config files. (Do not do this whilst the game is running, it is likely to cause a hard crash!)

To reset all the Biomes simply delete the `biomes` folder and start Minecraft, all the JSON files will be created again.
(Do not do this whilst the game is running, it is likely to cause a hard crash!)

## General Config
Fog World also uses the Forge config system for a few global options these are split between client and common (server).
It is recommended to use a mod like [Configured](https://www.curseforge.com/minecraft/mc-mods/configured) to set these options in-game.

### Client Config

`fogEnabled` This option allows you to disable Fog for all biomes regardless of any of the JSON configs you may have set.

`incompatibleModsWarning` Fog Worls has a list of mods (like OptiFine) which is considered incompatible, if these mods are found whilst loading a dismissable warning will be issued during load. This option allows you to disable the warning.

### Common (Server) Config

`poisonousFogEnabled` This option allows you to disable the poisonous Fog for all biomes regardless of any of the JSON configs you may have set.

## Are Configs required on servers?

Fog Rendering related config options (fogEnabled, fogDensity, fogColorRed, FogColorGreen, fogColorBlue) is only needed on client configs and will have no effect is set on a server.

Poison Fog related options (poisonousFogEnabled, poisonTicks, poisonDamage) are needed both on the server and the client.

## Troubleshooting
### I have set a custom config for a biome from mod <em>x<em> and it's not working!

Other mods are able to Override Fog World's fog Rendering during load, you can check if this is the case by looking for a JSON file called `overriden_biomes.json` in the `biomes` directory. Any biome listed in that file will not get custom Fog. 

To find what mod requested the override you can check the latest log file and look for a line like this: `Fog World: Registered Biome Override for "biome". Override requested by mod with modid: "mod"`.