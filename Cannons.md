# Build a cannon
All cannon design have required blocks, like barrel and a firing trigger. But there are also optional block like redstone wires/repeaters/torches and chest/signs which are not always needed.
However wiring a cannon with redstone allows you to fire from a distance, or set up a trap. Redstone wiring and repeaters are interchangeable and are connected to the backside button or torch of the cannon. Redstone torches are placed underneath the barrel for all designs.

Chests are important for auto reloading and will transfer gunpowder and a projectile to the cannon before firing. A cannon can auto reload when fired with redstone (needs cannon design: autoreloadRedstone) or when fired by a player (shift+right click the torch).

Signs makes cannons moveable and can therefore be on a ship. When placing the sign, ensure the cannon is properly made, and then place the sign - no text is needed, it will be auto-generated for you. Chest and Signs share the same id in the schematic design and can be placed on several different locations on the barrel.
Lets check what the default designs look like:

## Classic
Three blocks of wool, 2 buttons on each side of the barrel and a torch on top, to fire the cannon. (Note: The cannon fires AWAY from the torch, so orient your cannon properly!)

Design for a classic cannon with some redstone:
(Note, Redstone and chest not required for functionality)
![Classic Cannon with redstone automation](https://media.forgecdn.net/attachments/138/391/2013-03-31_15.28.54.png)

# Operating a cannon
When you created a cannon you will get a message: "Cannon created". Now you have a fully functional cannon, but what can you do with it?

## Loading
The first thing would be loading a cannon, which consists of 4 steps:

### Cleaning: 
First you need to clean the barrel with a ramrod (default: stick). You can change this item via config file. Click the barrel until the cannon is clean enough for firing. If your cannon does not produce much soot (cannonDesign/sootPerGunpowder) you don't have to clean it all the time. To disable this feature set sootPerGunpowder:0 and startingSoot:0 in you cannon design.
### Loading gunpowder: 
Second you have to load gunpowder. Do this by clicking the barrel with the gunpowder item (changeable in the cannon design). The more gunpowder you load, the faster the projectile will be. Note there is a maximum gunpowder which is recommended by the manufacturer. However you can overload the cannon with gunpowder to get the boost in range. But the cannon can explode when too much gunpowder is loaded.
TIP: If you click a loaded cannon with the thermometer (gold nugget) you get the explosion probability.
### Loading projectile: 
Next step would be loading a cannonball by right clicking with the projectile on the barrel. You have different projectiles (e.g: cobblstone, tnt, ...) in the vanilla Cannons plugin, but I recommend to create you own cannonballs. A detailed description is in the next section.
Pushing projectile: Final step is pushing the projectile into the barrel to fix the charge. If the this is done the cannon is ready to fire. How often the projectile needs to be pushed can be set in the cannon design via projectilePushing.
### Aiming
You can fire now, but we should first adjust the cannon to hit the target. Adjusting can be done manually or automatically if you look in the direction you want to fire:

Manually aiming is done by right clicking the barrel with no item in the hand (changeable via main config). You can aim up/down and left/right. Use shift+right click to invert the aiming (e.g. Click the upper part and still aim down).
Autoaiming can be activated by clicking the cannon with the auto aiming item (clock). When you have entered the aiming mode you can change the angle by looking in the direction and holding shift. If you don't press shift it will not change the angle.
If you stop aiming for a short time you will get an redstone lamp as impact marker (not supported by spigot). Note: The cannon has to be loaded which a projectile to get an impact marker.

## Firing
You are aiming at the target and the cannon is loaded? Firing can be done by clicking the torch on the cannon (rightClickTrigger), the button on the back (redstoneTrigger), via redstone torch underneath the barrel (redstoneTorch) or with redstone wiring/repeater of the back button (restoneWireAndRepeater). After activating one of these things the cannon will fire after a short time (fuseBurnTime). Note: You can also reload the cannon from a chest with shift+right click on the torch or use redstone autoreload (cannons design).

# Projectiles
What would a cannon be without a projectile?

## Classic cannonball: cobblestone
Most of the player will have more than enough cobblestone, therefore the properties of this cannonball are moderate. It is a very simple projectile which creates a small explosion on impact. Despite the projectile can destroy obsidian, stationary water/laver since it has the superbreaker ability.

## Bunker Buster (Hardened Cannonball): diamond
This hardened cannonball can penetrate up to 5 blocks before exploding; destroying all the blocks it hits. Great for getting into a tough spot or hitting multiple ships with one shot.

## Canistershot: melon seed
This projectile consists of several smaller projectiles which will be fired at once with a large spread. It turns the cannon in a giant shotgun with devastating effect on unarmored targets. It has no effect on blocks.

## Clusterbomb: TNT
This projectile is more advanced than the 'classic' cannonball. After impact this projectile will spawn several primed TNT blocks which explode after 1s.

## Teleporting: enderpearl
This is a demonstrator for the teleporting features of cannons. There are two possibilities available: teleporter, observer. The teleporter will teleporter you to the impact of the projectile, while the observer will show you the impact and then teleports you back to the cannon. However you are vulnerable in that time. So be careful.

## Fireworks: rocket
The firework projectile has 4 different design files (firework1.yml - firework4.yml). The firework1 projectile is loaded with simple gunpowder paper rocket ('401:0'). The projectile will explode after a fuse time of 1s and a firework effect will be created on the impact location. Further several new firework projectiles are spawned.

# Further Info
A video on this resource can be found below. Please note, not all features show in the video are available for use on Chivalry.
https://www.youtube.com/watch?v=g-boSAAQFB0