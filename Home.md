This is a **Minecraft Forge** mod which adds a **Wooden Hopper** to the game.

![Wooden Hopper](https://raw.githubusercontent.com/cech12/WoodenHopper/1.16/material/hopper.png)

## Features
* The Wooden Hopper acts like a vanilla hopper but: 
  * It is only half as fast as a vanilla hopper (16 ticks instead of 8) (configurable).
  * It has only one slot.

## Crafting

![Crafting recipe](https://raw.githubusercontent.com/cech12/WoodenHopper/1.16/material/crafting.png)

To craft the Wooden Hopper you need five Planks ("minecraft:planks") and one Chest ("forge:chests/wooden").

Collecting a Chest unlocks the recipe in vanilla recipe book.

## Interface

![Interface](https://raw.githubusercontent.com/cech12/WoodenHopper/1.16/material/interface.png)

The interface of the Wooden Hopper looks like the interface of a vanilla hopper. But instead of having five slots it has only one.

## Config

### woodenHopperCooldown
You can set the cooldown of the Wooden Hopper with the config option `woodenHopperCooldown`.
This value sets the time (in ticks) between two operations of a Wooden Hopper.

Examples:
* 8 - same time as a vanilla hopper
* 16 - twice the time of a vanilla hopper (**default value**) 

### woodenHopperPullItemsFromWorldEnabled (since version 1.1.0)
You can enable/disable pulling item entities lying above the Wooden Hopper with the config option `woodenHopperPullItemsFromWorldEnabled`. The tooltip informs the player about the missing functionality when it is disabled.

Values:
* true - enabled (**default value**)
* false - disabled

### woodenHopperPullItemsFromInventoriesEnabled (since version 1.1.0)
You can enable/disable pulling items from inventories above the Wooden Hopper with the config option `woodenHopperPullItemsFromInventoriesEnabled`.
This also includes the inventories of other Wooden Hoppers. This config options has no effect on the pushing mechanism. The tooltip informs the player about the missing functionality when it is disabled.

Values:
* true - enabled (**default value**)
* false - disabled

## Compatibility

This mod is highly compatible with all chests and other containers of multiple mods. If you encounter any compatibility issue, please let me know on [Github](https://github.com/cech12/WoodenHopper/issues).or in the comment section.

### Hopper+ (not compatible)
This mod is **not** compatible with [Hopper+](https://www.curseforge.com/minecraft/mc-mods/hopper), because it is not open source and I cannot go through the code to find the issue.