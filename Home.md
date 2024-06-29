This is a **Minecraft Forge mod** which adds some useful hats to the game. 

![All Hats](https://github.com/cech12/UsefulHats/blob/material/material/wiki/all_hats.png)

* [Aquanaut Helmet](Aquanaut-Helmet): Conduit Power effect for 1 minute
* [Bunny Ears](Bunny-Ears): Jump Boost effect and eat faster
* [Chopping Hat](Chopping-Hat): chopping is faster
* [Ender Helmet](Ender-Helmet): teleport to defined position
* [Halo](Halo): no monster attacks you
* [Lucky Hat](Lucky-Hat): Luck effect
* [Mining Hat](Mining-Hat): mining is faster
* [Mushroom Hat](Mushroom-Hat): eat automatically when hungry
* [Postman Hat](Postman-Hat): Speed effect while running
* [Shulker Helmet](Shulker-Helmet): Levitation effect
* [Straw Hat](Straw-Hat): Digging with a shovel (or mining with a hoe since 1.16) is faster
* [Stocking Cap](Stocking-Cap): A stylish stocking cap with a christmas design in december.
* [Wing Helmet](Wing-Helmet): Slow Falling effect while falling

All included hats can be dyed and configured.

## Dependencies

### Fabric & Quilt

The Fabric / Quilt version needs the following mods:

- Fabric API ([Github](https://github.com/FabricMC/fabric), [Curseforge](https://www.curseforge.com/minecraft/mc-mods/fabric-api), [Modrinth](https://modrinth.com/mod/fabric-api)) 
- Cloth Config API ([Github](https://github.com/shedaniel/cloth-config), [Curseforge](https://www.curseforge.com/minecraft/mc-mods/cloth-config), [Modrinth](https://modrinth.com/mod/cloth-config))

### Lucent
The [Mining Hat](Mining-Hat) uses the light effect of Lucent mod ([Curseforge](https://www.curseforge.com/minecraft/mc-mods/lucent), [Modrinth](https://modrinth.com/mod/lucent)), if it is installed. (Since 1.19.2-3.0.2.0)

### Trinkets
All hats can be placed into the head/hat slots of Trinkets mod ([Curseforge](https://www.curseforge.com/minecraft/mc-mods/trinkets), [Modrinth](https://modrinth.com/mod/trinkets)) since 1.20.4-5.1.1.0. The head/hat slot is added by this mod by default, but it can be changed or removed by datapacks.

### Accessories
All hats can be placed into the hat slot of Accessories mod ([Github](https://github.com/wisp-forest/accessories/), [Curseforge](https://www.curseforge.com/minecraft/mc-mods/accessories), [Modrinth](https://modrinth.com/mod/accessories)) since 1.21-6.0.2.0. The hat slot is added by this mod by default, but it can be changed or removed by datapacks.

### Curios Continuation
All hats can be placed into the head slot of Curios Continuation mod ([GitHub](https://github.com/SSKirillSS/Curios), [Curseforge](https://www.curseforge.com/minecraft/mc-mods/curios-continuation), [Modrinth](https://modrinth.com/mod/curios-continuation)) since 1.21-6.1.1.0. The head slot is added by this mod by default, but it can be changed or removed by datapacks.

### Baubles 2
All hats can be placed into the head slot of Baubles 2 mod ([Github](https://github.com/Tanticle/baubles), [Curseforge](https://www.curseforge.com/minecraft/mc-mods/baubles-2), [Modrinth](https://modrinth.com/mod/baubles-2)) since 1.21-6.0.1.0.

### Curios
All hats can be placed into the head slots of Curios mod ([Curseforge](https://www.curseforge.com/minecraft/mc-mods/curios), [Modrinth](https://modrinth.com/mod/curios)) since mod version 1.7.0. This could be deactivated with the config value **isCuriosEnabled**. In 1.20.4-5.0.0.0 this config option was removed, because the corresponding Curios item tag could be changed to deactivate this behaviour. Since 1.20.6-5.2.0.0 one Curios head slot is added by default. Since 1.21-6.0.0.0 Curios  is not supported any longer, because it does not get updates for Minecraft 1.21 or later.

***How to add a Curios head slot***

Before 1.20.6-5.2.0.0 the Curios head was not added by this mod by default, but it could be added with the config **curiosAddHeadSlot** (since 1.8.4), by other mods or [by yourself](https://github.com/TheIllusiveC4/Curios/wiki/How-to-Use:-Users). The corresponding config file was called _usefulhats-common.toml_ and could be found in **config** directory of your game. Changes to this setting only take effect after restarting the game.

### Baubles
All hats can be placed into the head slot of [Baubles Reborn mod](https://www.curseforge.com/minecraft/mc-mods/baubles-reborn) since mod version 1.8.3. This can be deactivated with the config value **baublesEnabled**. Since 1.19-3.0.0.0 Baubles Reborn is not supported any longer

## Settings file

### Since 2.0.0.0
There is a **defaultconfig** directory, where you can find it. If you change something there it has only an effect on new savegames. For existing savegames you need to go to the **serverconfig directory of the savegame**. 

### Before 2.0.0.0
There is a **config** directory, where you can find it. If you change something there it has only an effect after a restart.

## Disabling single hats

### Since 2.0.0.0
Hats crafting recipes can be changed or removed with a datapack or with the mod CraftTweaker, KubeJS or other similar mods. 

### Before 2.0.0.0
All hats crafting recipes could be disabled in the mod specific settings file.
