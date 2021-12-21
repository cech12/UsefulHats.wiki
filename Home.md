This is a **Minecraft Forge mod** which adds some useful hats to the game. 

![All Hats](https://github.com/cech12/UsefulHats/blob/material/material/wiki/all_hats.png)

* [Aquanaut Helmet](Aquanaut-Helmet): Conduit Power effect for 1 minute
* [Bunny Ears](Bunny-Ears): Jump Boost effect and eat faster
* [Chopping Hat](Chopping-Hat): chopping is faster
* [Ender Helmet](Ender-Helmet): teleport to defined position
* [Halo](Halo): no monster attacks you
* [Lucky Hat](Lucky-Hat): Luck Effect while fishing and fighting
* [Mining Hat](Mining-Hat): mining is faster
* [Mushroom Hat](Mushroom-Hat): eat automatically when hungry
* [Postman Hat](Postman-Hat): Speed effect while running
* [Shulker Helmet](Shulker-Helmet): Levitation effect
* [Straw Hat](Straw-Hat): Digging with a shovel (or mining with a hoe since 1.16) is faster
* [Stocking Cap](Stocking-Cap): A stylish stocking cap with a christmas design in december.
* [Wing Helmet](Wing-Helmet): Slow Falling effect while falling

All included hats can be dyed and configured.

## Settings file

### Since 2.0.0.0
There is a **defaultconfig** directory, where you can find it. If you change something there it has only an effect on new savegames. For existing savegames you need to go to the **serverconfig directory of the savegame**. 

### Before 2.0.0.0
There is a **config** directory, where you can find it. If you change something there it has only an effect after a restart.

## Disabling single hats

### Since 2.0.0.0
Hats can be disabled with a datapack or with the mod CraftTweaker. 

### Before 2.0.0.0
All hats can be disabled in the mod specific settings file.

## Curios
All hats can be placed into the head slots of [Curios mod](https://www.curseforge.com/minecraft/mc-mods/curios) since mod version 1.7.0. This can be deactivated with the config value **curiosEnabled**. 

### How to add a Curios head slot

The Curios head is not added by this mod by default, but it can be added by other mods or by the [Curios configuration](https://github.com/TheIllusiveC4/Curios/wiki/How-to-Use:-Users). To do this, you only need to download [this configuration file](https://github.com/cech12/UsefulHats/blob/material/material/compat/curios-server.toml) and overwrite the existing (and empty) one in **serverconfig** directory of your savegame. You can put this file also in the **defaultconfig** directory of your game to affect new savegames.

**Since 2.0.1.0:** The config **curiosAddHeadSlot** was removed. To add a head slot, please use the Curios configuration. 

**Before 2.0.1.0**: A head slot could be added with the config **curiosAddHeadSlot** (since 1.8.4),

## Baubles
All hats can be placed into the head slot of [Baubles Reborn mod](https://www.curseforge.com/minecraft/mc-mods/baubles-reborn) since mod version 1.8.3. This can be deactivated with the config value **baublesEnabled**.

