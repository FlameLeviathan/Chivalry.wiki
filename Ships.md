# TODO
* AA Director

# Ships Overview
Airships are the main way to travel in the overworld. They are not too complicated and can take many shapes and forms. The opportunities are endless and open for you to design as you please! This is all achieved through the Movecraft plugin. 

There are currently four options for Airships:
[Airskiff](#Airskiff), [Airship](#Airship), [BigAirship](#BigAirship), and [Cargoship](#Cargoship)

## Making a ship
In order to construct a ship, you must meet some base requirements. Those requirements are outlined below per ship. Each ship will require a certain number of engines (Redstone Blocks), Fuel, Lift blocks (such as wool) and can only be a certain number of blocks. Once you have constructed your ship, You must then place a sign on the ship that has the top line with the type of the ship: for instance `Airship`. <INSERT EXAMPLE PHOTO BELOW>

The ships require Redstone blocks to function which act as their engines of sorts. To power these engines, a furnace must be placed on the ship and have an acceptable power source inside. These power sources include: **Coal, Coal Blocks**

## Combat
Ships can also have [Cannons](https://github.com/FlameLeviathan/Chivalry/wiki/What-To-Know#cannons) on them! They require you to place a sign on the cannon to ensure that the cannons function properly while on the ship. Failing to place a sign on the cannon could break both the cannon and your ship, so please be careful of this.

## Sinking a ship
Each Airship can be sunk if a certain amount of damage is taken. At this point the ship will begin to sink and is unable to be recovered.
When looking at the configuration of ships below keep in mind
`sinkPercent` is if the craft drops below that percent of its required flyblocks, then the ship will begin to sink.
`overallSinkPercent` is if the craft drops below that percent of its total blocks, then it will begin to sink.

## Saving and repairing a ship
Ships can be repaired if they are damaged. However it will require the blocks needed to repair the ship, and a repair cost fee. The same signs used to repair a ship, are used to save your ship as a schematic that you can use later. This allows for you to make copies of your ships should you have the resources. The guide for that is still being written.

### Signs
The sign to repair your ship is as follows
```
Repair:
<Ship name>
```
Please note that you should only have one ship with that name saved as a repair or schematic file. So make sure the name is unique!

Then when piloting the ship, left click the sign. This will save your ship to a file for your player. When your ship is saved, a schematic is saved to your player file and can be used later for ship construction at the ship barge.

### Repairing the ship
When the ship is damaged, you can right click the same repair sign to repair the ship. It will outline what resources you need and the costs of repairing.

## Piloting
To pilot the ship, many options exist. It is recommended to use the stick piloting method as it is more freeing and enjoyable.

### Control Signs
Control signs are signs merged to a craft which affect either the behaviour of the craft, or that of the entities on it. While some signs are convenient to use over the control commands, none of them are mandatory for basic craft functionality.

#### Basic Signs:

##### Craft:
`
<Type Of Craft>
`

This sign allows a player to pilot a craft by right clicking the sign with an empty hand, rather than typing /pilot <Type of Craft>. The first line of the sign must be the type `type` of the ship that is constructed or desired. While this is all that is necessary for the sign to work, it is customary to name the craft and/or the owner

##### Release:
`
Release
`

This sign will release any craft piloted by the player when right clicked. However, be aware that if a craft released by this method will not check for any blocks merging with it, and as such, it is possible to accidentally merge a craft with adjacent blocks if not careful.

The command `/release` will also release your ship.

#### Movement Signs:

##### Cruise:
`
Cruise: OFF
`

This sign moves the craft in the direction it is facing by an increment of `cruiseSkipBlocks`. This type of movement sign must be placed on a wall, and the craft will move in the direction of the wall that it is placed against. It is recommended to only allow these to move forwards, as it can be used to jump in any direction.

The command `/cruise` also allows for this and other directional options, instead of using signs. 


##### Helm:
`
[Helm]
`

This sign will turn the craft either left or right, depending on whether it is left clicked or right clicked. If the configuration option `rotateAtMidpoint` is set to true, the craft will rotate about the center of the craft. Otherwise, the craft will rotate about the [Helm] sign that is clicked.

To rotate the ship, you can also use the `/rotate` command.

##### Ascend/Descend:
`
Ascend: OFF
`

`
Descend: OFF
`

Ascend and Descend signs will move a craft vertically by the increment `cruiseSkipBlocks`. However, if a value of `vertCruiseSkipBlocks` is provided in the configuration file, the craft will move by that value instead.


##### Relative Move:
`
Rmove:
<x>,<y>,<z>
`

The second line will specify the movement in the format X,Y,Z where X is the number of blocks to move left (negative) or right (positive), Y is the number of blocks to move down (negative) or up (positive), and Z is the number of blocks to move backwards (negative) or forwards (positive), For example, specifying 1,-2,3 would move the craft 1 block to the left, 2 blocks down, and 3 blocks forwards. The direction of the move is interpreted from the sign's orientation. This sign must be placed on the side of a block. To prevent abuse, this is typically limited by the maxStaticMove setting. Also this sign will not function unless canStaticMove is set to true in the configuration of the ship type. Using these signs it is possible to make a craft that can be controlled with no pilot tool.

### Control Alternatives
#### Pilot Commands
When on a ship you can run `/pilot <ship type>` to bypass the need for a sign.

`/rotate <direction` will rotate your ship in the direction that you specified

#### Pilot Stick
When piloting a ship, you can use a stick in your hand a a pilot tool. When flying a ship, simply look in the direction you wish to fly and right click the stick. You can hold right click on the stick to simply just fly in the direction you are looking.

### Issues when piloting
#### Craft Disabled Message
This message means that you do not have enough engines (redstone blocks) on your ship. Please ensure you are meeting the % amount of engines for your respective craft.

#### Block in the path of flight
This means - quite literally - that there is a block that is preventing your aircraft from moving in that direction. If you placed a block while piloting a ship, re-pilot the ship to add the new block(s) to your ship!

#### Not enough fly block
This means you are missing a specific block required to fly - typically the engine listed above. However you may also need more wool. The wool can be any color regardless of the game saying white_wool. It simply is generalizing the wool type for your understanding but does not require white wool.


# Ship Types and stats
Each ship has a different type name, size minimums and maximums. There are certain blocks that are allowed, and some that are not. You can find all the configuration of available ship types below. 

May this allow you to make the best ship for victory!
## Airskiff
Below is the configuration of an Airskiff:
```
name: Airskiff
maxSize: 2000
minSize: 10
allowedBlocks:
    - "#planks"
    - water
    - lava
    - "#logs"
    - "#glass"
    - dispenser
    - note_block
    - sticky_piston
    - piston
    - piston_head
    - sticky_piston
    - piston
    - piston_head
    - "#wool"
    - gold_block
    - "#slabs"
    - bookshelf
    - torch
    - fire
    - "#stairs"
    - "#chests"
    - redstone_wire
    - diamond_block
    - crafting_table
    - furnace
    - blast_furnace
    - smoker
    - "#signs"
    - "#doors"
    - ladder
    - lever
    - "#pressure_plates"
    - redstone_torch
    - redstone_wall_torch
    - "#buttons"
    - "#fences"
    - cake
    - repeater
    - "#trapdoors"
    - iron_bars
    - "#fence_gates"
    - brewing_stand
    - cauldron
    - redstone_lamp
    - ender_chest
    - tripwire_hook
    - tripwire
    - emerald_block
    - beacon
    - flower_pot
    - "#heads"
    - "#anvil"
    - comparator
    - daylight_detector
    - redstone_block
    - hopper
    - activator_rail
    - slime_block
    - coal_block
    - smooth_stone
    - bell
    - cartography_table
    - composter
    - fletching_table
    - grindstone
    - lantern
    - lectern
    - loom
    - smithing_table
    - stonecutter
    - andesite
    - polished_andesite
    - "#banners"
    - campfire
    - hay_block
    - prismarine
    - prismarine_bricks
    - dark_prismarine
    - "#leaves"
    - soul_lantern
    - rail
    - shroomlight
    - chain
    - glowstone
    - diorite
    - polished_diorite
    - "#terracotta"
    - "#concrete"
    - wall_torch
    - snow
    - snow_block
    - sea_lantern

forbiddenBlocks:
    - piston_head

moveEntities: true
onlyMovePlayers: false
useGravity: false
canFly: true
rotateAtMidpoint: true
canCruise: true
cruiseSpeed: 1.5
cruiseSkipBlocks: 1
maxHeightLimit: 256
maxHeightAboveGround: 256
collisionExplosion: 0.0
fuelBurnRate: 1.0
explodeOnCrash: 2.0
sinkSpeed: 3.0
detectionMultiplier: 20.0
underwaterDetectionMultiplier: 2.0
smokeOnSink: 1
keepMovingOnSink: true
allowCannonDirectorsSign: true
speed: 10.0
tryNudge: false
sinkPercent: 85.0
overallSinkPercent: 85.0
flyblocks:
    "#wool": #wool represents lift
        - 50.0
        - 100.0
    "#chests": # limit chests to make big airships important for merchant missions
        - 0.0
        - N2
    [dispenser,hopper,dropper]: # dispensers and hoppers can be used for inventory too, so limit them as well
        - 0.0
        - 6.0
    redstone_block: # redstone represents engines
        - 8.0
        - 100.0
    "#anvil": # anvils are OP armor, so limit it
        - 0.0
        - 1.0
    obsidian: # so is obsidian
        - 0.0
        - 1.0
    water: # so is water
        - 0.0
        - 1.0

```

## Airship
Below is the configuration of Airships:
```
name: Airship
maxSize: 7000
minSize: 2000
allowedBlocks: 
    - "#planks"
    - water
    - lava
    - "#logs"
    - "#glass"
    - lapis_block
    - dispenser
    - note_block
    - "#beds"
    - sticky_piston
    - piston
    - piston_head
    - "#wool"
    - gold_block
    - iron_block
    - "#slabs"
    - bricks
    - bookshelf
    - torch
    - fire
    - "#stairs"
    - "#chests"
    - redstone_wire
    - diamond_block
    - crafting_table
    - furnace
    - blast_furnace
    - smoker
    - "#signs"
    - "#doors"
    - ladder
    - lever
    - "#pressure_plates"
    - redstone_torch
    - redstone_wall_torch
    - "#buttons"
    - clay
    - "#fences"
    - netherrack
    - glowstone
    - cake
    - repeater
    - "#trapdoors"
    - "#stone_bricks"
    - iron_bars
    - "#fence_gates"
    - nether_bricks
    - enchanting_table
    - brewing_stand
    - cauldron
    - end_stone
    - dragon_egg
    - redstone_lamp
    - ender_chest
    - tripwire_hook
    - tripwire
    - emerald_block
    - beacon
    - "#walls"
    - flower_pot
    - "#heads"
    - "#anvil"
    - comparator
    - daylight_detector
    - redstone_block
    - hopper
    - quartz_block
    - chiseled_quartz_block
    - quartz_pillar
    - smooth_quartz
    - activator_rail
    - dropper
    - "#terracotta"
    - "#concrete"
    - slime_block
    - "#carpets"
    - coal_block
    - end_stone_bricks
    - smooth_stone
    - bell
    - cartography_table
    - composter
    - fletching_table
    - grindstone
    - lantern
    - lectern
    - loom
    - smithing_table
    - stonecutter
    - andesite
    - polished_andesite
    - "#banners"
    - campfire
    - hay_block
    - prismarine
    - prismarine_bricks
    - dark_prismarine
    - "#leaves"
    - soul_lantern
    - rail
    - shroomlight
    - chain
    - glowstone
    - diorite
    - polished_diorite
    - wall_torch
    - snow
    - snow_block
    - snow
    - snow_block
    - sea_lantern

forbiddenBlocks:
    - piston_head

moveEntities: true
onlyMovePlayers: false
useGravity: false
canCruise: true
rotateAtMidpoint: true
canFly: true
maxHeightLimit: 256
maxHeightAboveGround: 256
vertCruiseSkipBlocks: 3
collisionExplosion: 0.0
detectionMultiplier: 10.0
underwaterDetectionMultiplier: 1.0
speed: 5.0
cruiseSkipBlocks: 4
cruiseSpeed: 0.5
fuelBurnRate: 2.0
sinkPercent: 85.0
overallSinkPercent: 60.0
tryNudge: false
canStaticMove: true
maxStaticMove: 2
moveblocks:
    redstone_block: # redstone represents engines
        - 1.0
        - 100.0
flyblocks:
    "#wool": #wool represents lift
        - 50.0
        - 100.0
    "#chests": # limit chests to make big airships important for merchant missions
        - 0.0
        - 1.0
    [dispenser,hopper,dropper]: # dispensers and hoppers can be used for inventory too, so limit them as well
        - 0.0
        - 2.0
    furnace: # Furnaces for cargo? really guys?
        - 0.0
        - N50
    "#anvil": # anvils are OP armor, so limit it
        - 0.0
        - 1.0
    obsidian: # so is obsidian
        - 0.0
        - 1.0
    water: # so is water
        - 0.0
        - 1.0
```
## Cargoship
Below is the configuration of Cargoships:
```
name: Cargoship
maxSize: 20000
minSize: 1000
allowedBlocks: 
    - "#planks"
    - water
    - lava
    - "#logs"
    - "#glass"
    - lapis_block
    - note_block
    - "#beds"
    - sticky_piston
    - piston
    - piston_head
    - "#wool"
    - gold_block
    - iron_block
    - "#slabs"
    - bricks
    - bookshelf
    - torch
    - fire
    - "#stairs"
    - "#chests"
    - redstone_wire
    - diamond_block
    - crafting_table
    - furnace
    - blast_furnace
    - smoker
    - "#signs"
    - "#doors"
    - ladder
    - lever
    - "#pressure_plates"
    - redstone_torch
    - redstone_wall_torch
    - "#buttons"
    - clay
    - "#fences"
    - netherrack
    - glowstone
    - cake
    - repeater
    - "#trapdoors"
    - "#stone_bricks"
    - iron_bars
    - "#fence_gates"
    - nether_bricks
    - enchanting_table
    - brewing_stand
    - cauldron
    - end_stone
    - dragon_egg
    - redstone_lamp
    - ender_chest
    - tripwire_hook
    - tripwire
    - emerald_block
    - beacon
    - "#walls"
    - flower_pot
    - "#heads"
    - "#anvil"
    - comparator
    - daylight_detector
    - redstone_block
    - hopper
    - quartz_block
    - chiseled_quartz_block
    - quartz_pillar
    - smooth_quartz
    - activator_rail
    - dropper
    - "#terracotta"
    - "#concrete"
    - slime_block
    - "#carpets"
    - coal_block
    - end_stone_bricks
    - smooth_stone
    - bell
    - cartography_table
    - composter
    - fletching_table
    - grindstone
    - lantern
    - lectern
    - loom
    - smithing_table
    - stonecutter
    - andesite
    - polished_andesite
    - "#banners"
    - campfire
    - hay_block
    - prismarine
    - prismarine_bricks
    - dark_prismarine
    - "#leaves"
    - soul_lantern
    - rail
    - shroomlight
    - chain
    - glowstone
    - diorite
    - polished_diorite
    - wall_torch
    - snow
    - snow_block
    - sea_lantern
    - "#walls"

forbiddenBlocks:
    - piston_head
    - stone_button
    - dispenser

moveEntities: true
onlyMovePlayers: false
useGravity: false
canCruise: true
rotateAtMidpoint: true
canFly: true
maxHeightLimit: 256
maxHeightAboveGround: 256
vertCruiseSkipBlocks: 3
collisionExplosion: 0.0
detectionMultiplier: 10.0
underwaterDetectionMultiplier: 1.0
speed: 3.0
cruiseSkipBlocks: 4
cruiseSpeed: 0.5
fuelBurnRate: 2.0
sinkPercent: 85.0
overallSinkPercent: 60.0
tryNudge: false
canStaticMove: true
maxStaticMove: 2
moveblocks:
    redstone_block: # redstone represents engines
        - 1.0
        - 100.0
flyblocks:
    "#wool": #wool represents lift
        - 50.0
        - 100.0
    "#chests": # limit chests to make big airships important for merchant missions
        - 0.0
        - 15.0
    [dispenser,hopper,dropper]: # dispensers and hoppers can be used for inventory too, so limit them as well
        - 0.0
        - 2.0
    furnace: # Furnaces for cargo? really guys?
        - 0.0
        - N50
    "#anvil": # anvils are OP armor, so limit it
        - 0.0
        - 1.0
    obsidian: # so is obsidian
        - 0.0
        - 1.0
    water: # so is water
        - 0.0
        - 1.0
```

## BigAirship
Below is the configuration of BigAirships:
```
name: BigAirship
maxSize: 20000
minSize: 7000
allowedBlocks:
    - "#planks"
    - water
    - lava
    - "#logs"
    - "#glass"
    - lapis_block
    - dispenser
    - note_block
    - "#beds"
    - sticky_piston
    - piston
    - piston_head
    - "#wool"
    - gold_block
    - iron_block
    - "#slabs"
    - bricks
    - bookshelf
    - torch
    - fire
    - "#stairs"
    - "#chests"
    - redstone_wire
    - diamond_block
    - crafting_table
    - furnace
    - blast_furnace
    - smoker
    - "#signs"
    - "#doors"
    - ladder
    - lever
    - "#pressure_plates"
    - redstone_torch
    - redstone_wall_torch
    - "#buttons"
    - clay
    - "#fences"
    - netherrack
    - glowstone
    - cake
    - repeater
    - "#trapdoors"
    - "#stone_bricks"
    - iron_bars
    - "#fence_gates"
    - nether_bricks
    - enchanting_table
    - brewing_stand
    - cauldron
    - end_stone
    - dragon_egg
    - redstone_lamp
    - ender_chest
    - tripwire_hook
    - tripwire
    - emerald_block
    - beacon
    - "#walls"
    - flower_pot
    - "#heads"
    - "#anvil"
    - comparator
    - daylight_detector
    - redstone_block
    - hopper
    - quartz_block
    - chiseled_quartz_block
    - quartz_pillar
    - smooth_quartz
    - activator_rail
    - dropper
    - "#terracotta"
    - "#concrete"
    - slime_block
    - "#carpets"
    - coal_block
    - end_stone_bricks
    - smooth_stone
    - bell
    - cartography_table
    - composter
    - fletching_table
    - grindstone
    - lantern
    - lectern
    - loom
    - smithing_table
    - stonecutter
    - andesite
    - polished_andesite
    - "#banners"
    - campfire
    - hay_block
    - prismarine
    - prismarine_bricks
    - dark_prismarine
    - "#leaves"
    - soul_lantern
    - rail
    - shroomlight
    - chain
    - glowstone
    - diorite
    - polished_diorite
    - wall_torch
    - sea_lantern

forbiddenBlocks:
    - piston_head

canCruise: true
rotateAtMidpoint: true
blockRemoteRotate: true
canFly: true
maxHeightLimit: 256
maxHeightAboveGround: 256
vertCruiseSkipBlocks: 4
collisionExplosion: 0.0
speed: 2.0
detectionMultiplier: 10.0
underwaterDetectionMultiplier: 1.0
cruiseSkipBlocks: 12
cruiseSpeed: 0.3
fuelBurnRate: 4.0
sinkPercent: 60.0
overallSinkPercent: 20.0
tryNudge: false
canStaticMove: true
maxStaticMove: 2
moveblocks:
    redstone_block: # redstone represents engines
        - 1.0
        - 100.0
flyblocks:
    "#wool": #wool represents lift
        - 50.0
        - 100.0
    "#chests": # limit chests to make big airships important for merchant missions
        - 0.0
        - 1.0
    [dispenser,hopper,dropper]: # dispensers and hoppers can be used for inventory too, so limit them as well
        - 0.0
        - 2.0
    furnace: # Furnaces for cargo? really guys?
        - 0.0
        - N50
    "#anvil": # anvils are OP armor, so limit it
        - 0.0
        - 1.0
    obsidian: # so is obsidian
        - 0.0
        - 1.0
    water: # so is water
        - 0.0
        - 1.0
```