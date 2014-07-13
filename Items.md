[![](http://i.imgur.com/GKcszRV.png)](http://ocdoc.cil.li/)

For those that don't like images: the wiki has moved to a new place, http://ocdoc.cil.li/.  
*This wiki will no longer be updated.*

****

This page lists all items OpenComputers adds to the game. Please check the recipes via NEI. Alternatively, here you can find a [graphical representation of the recipes here](http://imgur.com/a/P4ovH). They are sorted alphabetically as far as I can tell.

Components
==========
Component items are items that when installed in a [[computer case|Blocks#basic-case]] or [[robot|Blocks#robot]] can be interacted with from Lua. See [[the page on this topic|ComponentAccess]] for more information.

Graphics Card
-------------
![GPU 1](http://i.imgur.com/3hIrAqz.png)
![GPU 2](http://i.imgur.com/g8EuzQB.png)
![GPU 3](http://i.imgur.com/Aj1fXue.png)

Used to change what's displayed on screens. Computers can control the buffer of a bound [[screen|Blocks#basic-screen]] via the [[GPU's API|Component/GPU]].
- Maximum resolution: 50x16/80x25/160x50.
- Maximum color depth: 1/4/8.
- Operations/tick: 1,1,4,2,2/2,4,8,4,4/4,8,16,8,8.

The operations refer to, from left to right: `copy`, `fill`, `set`, `setBackground` and `setForeground`. The number indicates the number *direct* calls that can be made to each of these functions on the graphics card *per tick* before an indirect call has to be made. See the [[page on component interaction|ComponentAccess]] for more information on direct calls.

Redstone Card
-------------
![Redstone Card](http://i.imgur.com/5d5OTZE.png)
![Redstone Card](http://i.imgur.com/XkbBzRn.png)

Allows reading and emitting redstone signals around the computer or robot. This uses [[the same API|Component/Redstone]] as the [[Redstone I/O block|Blocks#redstone-io]].

The second tier of this card allows interaction with other mods' redstone extensions. If the respective mods are also installed, this supports simple and bundled redstone signals for RedLogic and/or MineFactory Reloaded's RedNet. It also supports wireless redstone interaction with both the Chickenbones and the SlimeVoid versions of Wireless Redstone.

Network Card
------------
![Network Card](http://i.imgur.com/8Jr0CRF.png)

Allows distant computers connected by other blocks (such as cable) to communicate by sending messages to each other.

See the [[network card component's API|Component/Modem]] to see how to send and receive messages.

Wireless Network Card
---------------------
![Wireless Network Card](http://i.imgur.com/lFt46aY.png)

This is an upgrade to [[normal network cards|Items#network-card]] that allows wireless sending of network messages in addition to normal ones.

Make sure to set the signal strength or no wireless packet will be sent, but keep in mind that sending wireless messages requires energy (configurable).

Linked Card
-----------
![Linked Card](http://i.imgur.com/ppCwGqw.png)

This card is crafted in pairs. The two resulting cards are "linked", and can communicate with each other over any distance, even across dimensions. They behave similar to network cards, except that no port has to be opened. They also consume more energy per sent packet.

Internet Card
-------------
![Wireless Network Card](http://i.imgur.com/SWgAQuL.png)

This card provides access to 'the interwebs'. It allows making HTTP requests and opening TCP sockets, unless disabled in the config. See the [[Internet API|API/Internet]].

Storage Devices
===============
While technically also components, you'll usually interact with components using the [[filesystem API|API/Filesystem]] or a couple of built-in programs (such as `ls` and `mkdir`) instead of using their [[component API|Component/Filesystem]] directly.

Per default, storage devices get auto-mounted in the `/mnt` directory, under a directory representing the first couple of letters of their component address. You can mount any storage device at multiple locations using the [[filesystem API|API/Filesystem]] or the `mount` program.

Floppy Disk
-----------
![Floppy Disk](http://i.imgur.com/sepsHZX.png)

Small and cheap storage device that can be inserted into [[disk drives|Blocks#disk-drive]], tier three [[computer cases|Blocks#superior-case]] and [[robots|Blocks#robot]].

Hard Disk Drive
---------------
![HDD Tier 1](http://i.imgur.com/cCdxvcb.png)
![HDD Tier 2](http://i.imgur.com/VotNUmU.png)
![HDD Tier 3](http://i.imgur.com/biISDTj.png)

Hard disk drives (HDDs) come in three tiers, with increasing storage capacity (each tier's capacity is configurable). They can store more data than a simple floppy, but are also more expensive to craft. They can also only be installed in [[computer cases|Blocks#basic-case]] and servers. They can *only* be installed in robots during the assembly phase. (Prior to 1.3: They can *not* be installed in robots.)

Memory
------
![Memory Tier 1](http://i.imgur.com/BzJt0UB.png)
![Memory Tier 1.5](http://i.imgur.com/jhq5UoY.png)
![Memory Tier 2](http://i.imgur.com/Q2CN47H.png)
![Memory Tier 2.5](http://i.imgur.com/53vkds0.png)
![Memory Tier 3](http://i.imgur.com/JJgpgAQ.png)
![Memory Tier 3.5](http://i.imgur.com/tLGcQDC.png)

Memory (RAM) comes in five tiers, with increasing sizes (each tier's size is configurable). They fall into the three item tiers like so: {1, 1.5}, {2, 2.5}, {3, 3.5}. Memory isn't really a component, since it does not provide any Lua callbacks, but it can be installed into [[computer cases|Blocks#basic-case]] to increase the available RAM of the computer, which allows running more complex programs.

Upgrades
========
Upgrades are normal components, but the can only be used by robots in the robot's upgrade slot.

Inventory Upgrade
-----------------
![Inventory Upgrade](http://i.imgur.com/jPAG9nS.png)

This upgrade provides inventory space to a robot. You will usually want to install at least one of these in a robot. Each upgrade provides an additional 16 inventory slots, up to a maximum of 64 slots. Thus, adding more than 4 inventory upgrades has no effect.

*Since version 1.3.*

Inventory Controller Upgrade
----------------------------
![Inventory Controller Upgrade](http://i.imgur.com/x14AQUx.png)

This upgrade allows the robot to interact in a more controlled fashion with inventories in the world. Robots with this upgrade can suck and drop items from and into specific slots in an inventory. This is particularly useful for interacting with advanced machines, where items have to go into specific slots, but can also come in handy for sorting systems.

Additionally, this upgrade allows the robot to take more control over its own inventory, and change its equipped item on its own.

*Since version 1.3.*

Angel Upgrade
-------------
![Angel Upgrade](http://i.imgur.com/rUmywgS.png)

This upgrade allows robots to place blocks in thin air, without a reference block, similar to a certain block by a certain mod this upgrade may or may not have been inspired by.

*Since version 1.2.6.*

Crafting Upgrade
----------------
![ Crafting Upgrade ](http://i.imgur.com/moVh4Be.png)

Enables robots to use the top left area of their inventory for crafting objects. Items have to be aligned as they would be in a crafting table.

See [[the component API|Component/Crafting]] on how to use it.

Generator Upgrade
-----------------
![Generator Upgrade](http://i.imgur.com/n5cOadU.png)

Can be used to generate energy from fuel on the go. Burns items to generate energy over time, based on their fuel value.

Note that fuel can only be inserted into the generator via [[its API|Component/Generator]], so you'll have to charge your robot up to a certain level using a [[charger block|Blocks#charger]] first.

Per default the generator's efficiency is at 80% of a BuildCraft Stirling Engine, i.e. it consumes the fuel at the same pace a Stirling Engine would, but only outputs 80% of the energy a Stirling Engine would.

Solar Generator Upgrade
-----------------------
![Solar Generator Upgrade](http://i.imgur.com/TUM0hOK.png)

Generates a little bit of energy during the day if the robot is under clear skies.

Sign I/O Upgrade
----------------
![Sign I/O Upgrade](http://i.imgur.com/CunXNbn.png)

Allows the robot to read and write signs in the world.

See [[the component API|Component/Sign]] on how to use it.

Navigation Upgrade
------------------
![Navigation Upgrade](http://i.imgur.com/AF7YD5t.png)

Allows the robot to tell its current position and facing. The position is relative to the center of the map that was used to craft the upgrade. The range in which the upgrade works depends on the size of the map that was used to craft the upgrade. The upgrade can be crafted together with another map to re-configure it and get the old map back.  [[Component/Navigation]]

Chunkloader Upgrade
-------------------
![Chunkloader Upgrade](http://i.imgur.com/9di2PX4.png)

This upgrade allows robots to act as a one-chunk chunkloader, allowing them to continue to operate even when no player is nearby / some other chunkloader is active.

*Since version 1.3.*

Battery Upgrade
---------------
![Battery Upgrade Tier1](http://i.imgur.com/WW5FMEb.png)
![Battery Upgrade Tier2](http://i.imgur.com/aRO6w4H.png)
![Battery Upgrade Tier3](http://i.imgur.com/IKpIDcA.png)

This upgrade increases the internal energy buffer of robots, allowing them to operate longer without having to return to a charger. Storage is increased by 10000/15000/20000.

*Since version 1.3.*

Containers
==========
Containers are special items that can be built into robots to allow changing components in the robot on the fly. They are basically specialized inventory slots.

Note that besides the items listed here, the Disk Drive also acts as a container, providing a dynamic floppy slot.

Card Container
---------------
![Card Container Tier1](http://i.imgur.com/WSAMXNL.png)
![Card Container Tier2](http://i.imgur.com/YPPQqTp.png)
![Card Container Tier3](http://i.imgur.com/8HclvCk.png)

This upgrade provides a card slot supporting a card up the tier of the container. For example, a tier two card container can take a tier two card.

*Since version 1.3.*

Upgrade Container
---------------
![Upgrade Container Tier1](http://i.imgur.com/pOIvgvd.png)
![Upgrade Container Tier2](http://i.imgur.com/anlqafO.png)
![Upgrade Container Tier3](http://i.imgur.com/5jm4EHE.png)

This upgrade provides an upgrade slot supporting an upgrade up the tier of the container. For example, a tier two upgrade container can take a tier two upgrade.

*Since version 1.3.*

Others
======

CPU
---
![CPU Tier 1](http://i.imgur.com/47DKZ8b.png)
![CPU Tier 2](http://i.imgur.com/iUVp5iY.png)
![CPU Tier 3](http://i.imgur.com/ZkzIJTv.png)

CPUs, while not acting as components, are required to make a computer start up. They also control the number of components that can be connected to a computer before it will not start anymore / crash.

Analyzer
--------
![Analyzer](http://i.imgur.com/yazJoJo.png)

Used to display information about blocks, such as their address and component name.
Also displays the error that caused a computer to crash if it did not shut down normally.

Note that if you hold `Ctrl` while analyzing a block, that block's address will be copied to your clipboard (if the block has an address, that is).

Server
------
![Tier 1 Server](http://i.imgur.com/wDBvRby.png)
![Tier 2 Server](http://i.imgur.com/o3vZscR.png)
![Tier 3 Server](http://i.imgur.com/pTiPm6e.png)

A Server can contain components like a Computer Case. Open a Server by having it selected in your hotbar and rightclicking (like opening an Ender Pouch, for example). A configured server can be placed into a [[Server Rack|Blocks#server-rack]], where it can then be powered on and perform like a normal computer. Servers can be controlled using a Remote Terminal, which will act like a portable Screen+Keyboard combo for the server.

Remote Terminal
---------------
![Remote Terminal](http://i.imgur.com/0FKsxxq.png)

The Remote Terminal can be bound to a single server, to allow controlling it from anywhere within the range configured in the [[Server Rack|Blocks#server-rack]] containing the Server.

Crafting
========

There are also a number of items that are exclusively used for crafting. As mentioned above, please consult your local NEI installation for recipes.