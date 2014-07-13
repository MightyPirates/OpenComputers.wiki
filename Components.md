[![](http://i.imgur.com/GKcszRV.png)](http://ocdoc.cil.li/)

For those that don't like images: the wiki has moved to a new place, http://ocdoc.cil.li/.  
*This wiki will no longer be updated.*

****

Components that can be accessed from Lua provide their own APIs. This section is the bastard child of the [[block|Blocks]] and [[item|Items]] section and the [[Lua API section|APIs]]. Read the [[article on component interaction|ComponentAccess]] to learn how to obtain access to these APIs.

You'll also want to have a look at the [[signals|Signals]] overview, to get an idea what signals (events) can be queued by which components.

OpenComputers Components
------------------------
These components come with the mod and allow interacting with blocks or items of the mod itself.
- [[Computer|Component/Computer]]
- [[Crafting Upgrade|Component/Crafting]]
- [[FileSystem|Component/FileSystem]]
- [[Generator Upgrade|Component/Generator]]
- [[Graphics Card|Component/GPU]]
- [[Internet Card|Component/Internet]]
- [[Navigation Upgrade|Component/Navigation]]
- [[Network Card / Wireless Network Card|Component/Modem]]
- [[Redstone Card|Component/Redstone]]
- [[Robot|Component/Robot]]
- [[Sign Upgrade|Component/Sign]]
- [[Hologram Emitter|Component/hologram]]

Adapter Block Components
------------------------
These components are for blocks from vanilla Minecraft and other mods that become available when said blocks are placed next to an [[Adapter block|Blocks#adapter]]. **Important**: these are only available when OpenComponents is also installed!
- Vanilla: [[Command Block|Component/CommandBlock]]
- Vanilla: [[Note Block|Component/NoteBlock]]
- Redstone in Motion: [[Carriage Controller|Component/RedstoneInMotion]]

Note that OpenComponents adds support for *a lot* more blocks than these. There is no list (look at the sources for details), but some of the bigger supported mods are BuildCraft, IndustrialCraft2, Thermal Expansion and Applied Energistics.