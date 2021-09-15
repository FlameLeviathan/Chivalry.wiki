# Overview
The Islands you see floating in the sky, generating as you fly are thanks to a plugin designed and programmed by yours truly, FlameKnight15. It is a plugin that procedurally generates islands as chunks on the server are loaded. It makes use of custom biome maps (which is why you may see a discrepancy between what your client says and what the island looks like. This is hoping to be fixed in a future version of the plugin.

Because this is a custom world generator built for Chivalry, typical structures from Minecraft do not generate. Rather the structures you see across the world are made custom by the staff or independent contributors to the Chivalry server!

What this means is that we have new and exciting structures and environments for you to explore, but there is not a way to venture to the End at this time. This functionality is being considered on how it would both positively and negatively affect the passive and active gameplay of Chivalry, so stay tuned and feel free to add your thoughts in the suggestions channel in the discord!

# How Does It Work
The plugin procedurally generates islands based on the seed of the world. So when a new chunk is loaded, the plugin will determine if blocks belong in that chunk or not. 

Once it has determined if blocks belong in that chunk, it will begin to figure out where in that chunk blocks do and do not belong (this helps create the floating aspect of the islands). If a block belongs in a location, it will then begin to figure out what block belongs in that location and then iteratively do this for every location in that chunk.

There is some fancy behind-the-scenes coding that helps the environment look the way it does and it is always improving. One of those fancy things is the world populators. These populators put ores, plants, trees, lakes, and more into the world to add some life. Eventually the list of populators will be extended to include structure generation.
# Biomes
Now all the components mentioned above are determined and affected by the biome(s) that the chunk is in. The seed of the world also determines the biome map. Having the biome map allows for changes in the terrain and new and exciting islands to be discovered and explored. Biomes are very new to this plugin and so they are always being developed, worked on, improved, and new biome types are being added.
# Structures
Structures have not been added yet and as this is the Alpha of Chivalry, please keep your eye out for their release and implementation!
# Mob Spawning
Currently, mob spawning functions with Vanilla Minecraft rules. So islands will populate as the parameters are met according to Minecraft's vanilla behavior.
# Other Features
This plugin has taken a lot of time to make. There is not much documentation online to make something like this so my hope is that the effort, trials, pains and victories are appreciated, engaging and most of all, exciting for you to explore and enjoy!