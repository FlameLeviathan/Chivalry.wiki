# Ships Overview
Airships are the main way to travel in the overworld. They are not too complicated and can take many shapes and forms. The opportunities are endless and open for you to design as you please! This is all achieved through the Movecraft plugin. 

There are currently two options for Airships:
[Airskiff](#Airskiff)
[Airship](#Airship)

## Making a ship
In order to construct a ship, you must meet some base requirements. Those requirements are outlined below per ship. Each ship will require a certain number of engines (Redstone Blocks), Fuel, Lift blocks (such as wool) and can only be a certain number of blocks. Once you have constructed your ship, You must then place a sign on the ship that has the top line with the name of the ship. <INSERT EXAMPLE PHOTO BELOW>

The ships require Redstone blocks to function which act as their engines of sorts. To power these engines, a furnace must be placed on the ship and have an acceptable power source inside. These power sources include: **Coal, Coal Blocks**

## Piloting
To pilot the ship, many options exist. It is recommended to use the stick piloting method as it is more freeing and enjoyable.

### Control Signs
Control signs are signs merged to a craft which affect either the behaviour of the craft, or that of the entities on it. While some signs are convenient to use over the control commands, none of them are mandatory for basic craft functionality.

#### Basic Signs:

##### Craft:
`
<Type Of Craft>
`

This sign allows a player to pilot a craft by right clicking the sign with an empty hand, rather than typing /pilot <Type of Craft>. The first line of the sign must be the type `name` provided in the .craft file. While this is all that is necessary for the sign to work, it is customary to name the craft and/or the owner

##### Release:
`
Release
`

This sign will release any craft piloted by the player when right clicked. However, be aware that if a craft released by this method will not check for any blocks merging with it, and as such, it is possible to accidentally merge a craft with adjacent blocks if not careful.

#### Movement Signs:

##### Cruise:
`
Cruise: OFF
`

This sign moves the craft in the direction it is facing by an increment of `cruiseSkipBlocks`, which is configured in the .craft file. This type of movement sign must be placed on a wall, and the craft will move in the direction of the wall that it is placed against. It is recommended to only allow these to move forwards, as it can be used to jump in any direction.


##### Helm:
`
[Helm]
`

This sign will turn the craft either left or right, depending on whether it is left clicked or right clicked. If the configuration option `rotateAtMidpoint` is set to true, the craft will rotate about the center of the craft. Otherwise, the craft will rotate about the [Helm] sign that is clicked.


##### Ascend/Descend:
`
Ascend: OFF
`

`
Descend: OFF
`

Ascend and Descend signs will move a craft vertically by the increment `cruiseSkipBlocks`. However, if a value of `vertCruiseSkipBlocks` is provided in the .craft file, the craft will move by that value instead.


##### Relative Move:
`
Rmove:
<x>,<y>,<z>
`

The second line will specify the movement in the format X,Y,Z where X is the number of blocks to move left (negative) or right (positive), Y is the number of blocks to move down (negative) or up (positive), and Z is the number of blocks to move backwards (negative) or forwards (positive), For example, specifying 1,-2,3 would move the craft 1 block to the left, 2 blocks down, and 3 blocks forwards. The direction of the move is interpreted from the sign's orientation. This sign must be placed on the side of a block. To prevent abuse, this is typically limited by the maxStaticMove setting in the .craft file. Also this sign will not function unless canStaticMove is set to true in the .craft file. Using these signs it is possible to make a craft that can be controlled with no pilot tool.





To rotate the ship, you can use the /rotate command or use the [Helm] sign. Please note: The sign must be placed on the ship. Right clicking and left clicking the sign will rotate the ship in the respective orientation to your click.

Ships can also have [Cannons](https://github.com/FlameLeviathan/Chivalry/wiki/What-To-Know#cannons) on them! They require you to place a sign on the cannon to ensure that the cannons function properly while on the ship. Failing to place a sign on the cannon could break both the cannon and your ship, so please be careful of this.

Each ship has maximum and minimum blocks required to build them. They also have limits imposed on what blocks can and cannot be on them. For instance, only two chests may be on an Airskiff. Please read over the linked documentation above to ensure you are utilizing your ship to its fullest!

Each Airship can be sunk if a certain amount of damage is taken. At this point the ship will begin to sink and is unable to be recovered.

Just as a ship is able to sink, it can be repaired. <ADD MORE DETAILS>

These ships are 100% Vanilla and require no mods to use or enjoy. They are powered by the Movecraft plugin. If you wish to explore the plugins and what possibilities could be found by using them on Chivalry, look at the pages above and the officially linked plugin page.

# Airskiff
# Airship