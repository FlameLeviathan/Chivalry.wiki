# Overview
A kingdom is a group of people that share the same lands and resources.\
Each kingdom has its own [resource points](https://github.com/CryptoMorin/KingdomsX/wiki/Introduction#resource-points), bank, upgrades, ranks, relation attributes and lands.\
Kingdoms can create or join [nations](https://github.com/CryptoMorin/KingdomsX/wiki/Introduction#nations). They have their own tax equations that can be changed when collecting taxes from the members. If a kingdom doesn't have enough money in the bank to pay server taxes, it'll be disbanded.
New kingdom don't need to pay taxes for a few days.\
You can rename your kingdom and set a lore for it using [/k rename](https://github.com/CryptoMorin/KingdomsX/wiki/Commands#rename) and [/k rename](https://github.com/CryptoMorin/KingdomsX/wiki/Commands#lore) commands. This will be displayed when a player moves to your land as a title, which is called **land indicators**.
Kingdom name and lore options can be modified in config.yml **kingdom-name** and **kingdom-lore** sections.

### Land
Basically a [chunk](https://minecraft.fandom.com/wiki/Chunk) is a land. Lands can be claimed by kingdoms to protect their chests, place turrets and structures. You can claim a land using the [/k claim](https://github.com/CryptoMorin/KingdomsX/wiki/Commands#k-claim) command. There are other advanced claiming commands that make this process way easier. The easiest way is to claim chunks from the map [/k map](https://github.com/CryptoMorin/KingdomsX/wiki/Commands#k-map)\
**Note:** You might come across the term `claim` somewhere. This simply refers to a land that is claimed. Not all lands are claimed. A land is technically any chunk that contains any sort of kingdom data.

#### Pacifism & Shields
Kingdoms can choose to be pacifist or not, they're not pacifist by default. A pacifist kingdom cannot invade and cannot be invaded.\
Kingdoms cannot go in pacifist mode after a certain amount of time after their last invasion.\
Whether you're pacifist or not, you can also purchase shields from the nexus settings to stop kingdoms from invading you. New purchased shields will add to your kingdom time shield if any is active.\
Shields costs and duration can be modified from `guis -> structures -> nexus -> settings -> shields`\
It's preferred to remove the pacifism (by removing the option for the GUI) and use shields only. This will encourage and motivate player to earn more resource points to keep their kingdom safe. New kingdoms will get a free shield for few days to prepare.

#### Resource Points
Commonly abbreviated to "RP", resource points are kingdoms main currency. You can use them to buy turrets, structures, shields, ammos and upgrades.
They can be produced from the **Resource Points Converter** in the kingdom's [Nexus](https://github.com/CryptoMorin/KingdomsX/wiki/Introduction#nexus). Unlike the old Kingdoms, if you close the GUI after putting items in the GUI, it'll return the items without converting anything. It works the same way if you use the **Back** button. You have to click **Apply**.\
Some items are blacklisted from converting to avoid mistakes and cheating. They're returned to the player's inventory.

You can get **one** resource point for every **5 non-special items** you put in the converter. Special items such as emeralds, diamonds, gold, irons and etc... give a specific amount of resource points **per item**.

All of these behaviours can be changed in `config.yml` -> `resource-points` section.

Other than resource points, kingdoms uses the money economy system (if available) for kingdom/nation creation, taxes, claiming a land etc. This economy system comes from any plugin that supports [Vault](https://www.spigotmc.org/resources/34315/). Plugins like [EssentialsX](https://www.spigotmc.org/resources/9089/) or [CMI](https://www.spigotmc.org/resources/3742/) (CMI provides their own Vault version) support Vault.


#### Powerups
Powerups are common boosters (such as damage boost, damage reduction, arrow damage boost and regeneration boost) that only work when you're standing in your land. It doesn't matter where your target is standing or where your arrow landed.\
Regeneration boost only works for eating regeneration, not any other regeneration such as the natural regeneration.


#### Might
Kingdom and nation ranks are determined by their might (/k top and /k nation top). Might equations can be found in `config.yml` -> `top-kingdoms` or `top-nations` -> `might`\
The default equation has resource points and the member count as its main factors. It's recommended to use `+` operator to keep this number low.\
When taxes are being collected (during the daily-checks-interval), the top 10 kingdoms and nations will be rewarded with money and resource points. You can change the top and reward amounts in `config.yml` -> `top-kingdoms` or `top-nations` -> `rewards`

#### Nexus
A nexus block is a [structure](https://github.com/CryptoMorin/KingdomsX/wiki/Mechanics#structure) that is the most important thing in your kingdom. These are some kind of "virtual" structures, meaning they don't have an item, they won't drop an item when broken, can be placed as many times as you want using [/k nexus](https://github.com/CryptoMorin/KingdomsX/wiki/Commands#k-nexus-open) command and they will be removed automatically once a land is unclaimed or invaded.\
Almost everything in your kingdom can be accessed and modified from your nexus such as ranks, upgrades, turret and structure shops, member list and etc...\
If another non-ally kingdom mines your nexus, it'll take a certain amount of resource points from your kingdom, so it's important to cover your nexus properly.
Nexus settings can be changed from `config.yml` -> `nexus`. There are also some options in **invasions.yml** that can change the invasion behaviour after a nexus land is invaded.

#### Relations
In Kingdoms you can have the following relationship with another kingdom:
* **Self:** You won't see this in-game. It's for config and API purposes. It's basically indicating that the target kingdom is yours.
* **Neutral:** You have no special relationship with this kingdom, or the target land or player doesn't belong to a kingdom.
* **Nation:** You're in the same nation with this kingdom without an individual relationship.
* **Ally:** You're allies with this kingdom.
* **Enemy:** You're enemies with this kingdom.

If you're in the same nation with a kingdom, you can still have an individual relationship with them. You can change this behaviour by changing `prioritize-kingdom-relations` and `allow-relations-between-nation-kingdoms` in relations.yml

Each relation has certain **attributes** that can change how kingdoms can interact with each other. Kingdoms can also have custom relation attributes. You can manage your kingdom's relation attribute by going to your nexus settings.\
One important thing to know is that the relation settings only apply to the kingdom itself, it won't change for other kingdoms that have a relationship with the kingdom. For example if you have `ceasefire` attribute off for allies, but your allies have it on, you can attack any of your ally members, but they cannot fight back until they disable that attribute for allies as well.

#### Ranks
Kingdom rank settings can be changed in `ranks.yml` file. These ranks are customizable by default. Each rank have its own unique **node** and **priority**, but other options such as the **name**, **color**, **symbol**, **material** and **max claims** can be the same. Nations are the same and use the same settings from `ranks.yml`
All these options except the material can be accessed as a [placeholder](https://github.com/CryptoMorin/KingdomsX/wiki/Placeholders) for both kingdoms and nations.\
Other than your own kingdom, rank permissions are also used after checking a relation attribute between two kingdoms. If the relation attribute is positive, it'll check the player's permission for some cases. For example, when placing blocks in another kingdom's lands, first it'll check if the kingdom relation allows such a thing between these two specific kingdoms, then if passed, it'll check if the player can place blocks with the rank they have.
* **Node:** The rank node is used to refer to an unique rank while managing a specific rank in-game or from the code.\
This name must be unique per kingdom, without spaces or special characters (even though it's possible)
* **Priority:** The highest rank (called `king` by default) has a priority of **0** and the lowest rank (called `member` by default) has a priority the same as the size of the ranks minus one. Although it's possible to do this from the API, rank priorities cannot be less than 0 or higher than the member rank priority.
* **Material:** This is only used to show the rank in the GUI.

<br>

### Nations
A nation is a group of kingdoms that share the same relation attributes. They're made as a replacement for kingdom relations, however having a relation with another kingdom outside of the nation is still possible. Nations are quite similar to kingdoms except they don't have any upgrades.
The kingdom that created the nation, is called the **capital**. The king of the capital is the king of the nation.\
Nation taxes are collected after player taxes are collected for each kingdom. If a nation cannot pay the taxes after it collected the taxes from each kingdom, it'll be disbanded.\
Nations use the same options as kingdoms option for almost 70% of the settings in configs.

Benefits of joining a nation:
* Increased max lands.
* When a kingdom that is in a nation gets invaded, the capital kingdom champion will spawn.
* Get notified when a kingdom that is a member of your nation gets invaded.
* Nation shield can be used for all the kingdoms.
* Nation Chat
* Nation Ranks
* Nation Zones

**Disadvantages**
* If your nation doesn't have a shield, players can invade any of the member kingdoms even if they have an active shield individually.
* Nation pacifism state is forced for kingdoms.
* When the capital champion is weaker than your kingdom.

#### Nation Zones
Nation zones are the lands around the capital kingdom's land. The default radius is 1, meaning 3x3 chunks around each land that belongs to the capital kingdom.
These zones are basically like Powercell structure, but they cannot be invaded, claimed or used for building by another kingdom that is not in the nation same nation as the capital kingdom.
In order to access these lands, you have the invade all the claimed nation lands around the land (3x3). Nation zones are not shown in the map. If the capital claims a land next to a claimed land from another kingdom that is not in the nation, the claimed land will not be affected by nation zones if it's inside of the 3x3 zone range.

<br>

### Taxes
Taxes are collected every 24hrs (real world time) by default from kingdom/nation bank. This can be changed in `config.yml` -> `daily-checks-interval` You cannot use resource points as the tax since players can't save resource points.
New kingdoms, members and nations are excluded from paying taxes for the first few days by default. This can be changed in `config.yml` -> `tax` -> `kingdom/nation` -> `age`
Kingdoms and nations can also set their own tax equation from their nexus settings.\
You can also perform a manual daily check using [/k admin dailycheck](https://github.com/CryptoMorin/KingdomsX/wiki/Commands#k-admin-dailycheck) command.\
This is a tree showing how the overall tax collection process works. Note that the age restrictions are not shown in this tree.

[//]: # "New chart, solid background version: https://i.imgur.com/7JXBvbo.png"
![Kingdoms Taxes](https://i.imgur.com/CKhGUhC.png)

# Commands
All the kingdoms commands are accessed from a main command **/kingdoms**\
**Aliases:**
* /kingdomx
* /kingdomsx
* /kingdom
* /k

All the command names and aliases are customizable in `commands.yml` config.

If you want to disable a command entirely, it's recommended that you disable it via `commands.yml` config instead of removing the permission.\
Also, it's possible to disable commands per WorldGuard region, for example if you don't want players to use [/k fly](https://github.com/CryptoMorin/KingdomsX/wiki/Commands#k-fly) in certain regions, you can use the command `/rg flag <region> blocked-cmds k_fly`

You can read about command permissions on the [Permissions](https://github.com/CryptoMorin/KingdomsX/wiki/Permissions) page.\
Command options (arguments) are either in **<>** or **[]**
**Options:**
* `<required>` - You **must** to use this argument in the command.
* `[optional]` - This argument **can** be used in the command.
The parameter names that are possible to be used in that specific parameter, are separated with **/** (e.g. `<first/second/third/...>`)\
All these rules mostly follow the [official Minecraft command syntax](https://minecraft.fandom.com/wiki/Commands#Command_guide).

<br>

___

## Commands


### Players
##### `/k help [page]`
Opens the interactive kingdoms help pages for the players. Only the commands that players have permission to are displayed in this list. So if you're op, you can see all the commands, or... can you?\
**Options:**
* `[page]` The page number.

##### `/k create`
**Syntax:** `/k create <name>`\
Create a new kingdom with the specified name. Duplicated and blacklisted names depend on the config options. This also can cost money if you're using Vault. Can be changed in `config.yml` -> `economy`\
**Options:**
* `<name>` The name of the kingdom. Must follow the naming convention specified in `config.yml` -> `kingdoms-name`

___
##### `/k rename`
**Syntax:** `/k rename <name>`\
Rename your kingdom. Duplicated and blacklisted names depend on the config options. This also can cost money if you're using Vault. Can be changed in `config.yml` -> `economy`\
**Options:**
* `<name>` The new name of the kingdom. Must follow the naming convention specified in `config.yml` -> `kingdoms-name`

___
##### `/k claim`
**Syntax:** `/k claim [auto | fill | x] [z]`\
Claims a land for your kingdom. All the claiming settings can be found in `claims.yml` option. Some are in `invasions.yml` that are for invasion purposes.\
**Options:**
* `[auto/fill/x]`
  * `auto` Begin to automatically claim lands as you go from one chunk to another. This will start by attempting to claim the current land you're standing in.
  * `fill` **attempts** to fill the shape (by claiming them) with connected borders that are marked by claimed lands. There are default limits to stop the server from lagging if the shape is not found or is too huge to claim. These options can be found in `claims.yml` -> `fill`
  * `x` The x axis of the chunk you want to claim.
* `<y>` Used only if `[x]` parameter from the previous parameter is used. The y axis of the chunk you want to claim.


___
##### `/k lore`
**Syntax:** `/k lore <description/remove>`\
Set your kingdom lore. This lore will display when players come from another land to your land. It might not display the lore depending if you came from the same land type. (Wilderness -> Wilderness, Another Kingdom -> Your Kingdom, etc...)\
You need to have `LORE` kingdom permission to use this command.\
**Options:**
* `<description>` The description of the lore. Supports color codes and must follow the rules specified in `config.yml` -> `kingdoms-lore` There also some special keyword such as `remove` to completely remove this lore.

___
##### `/k tag`
**Syntax:** `/k tag <name/remove>`\
Set your kingdom's tag. This tag is usually a small name (smaller than the kingdom's name) that serves as a cosmetic placeholder `%kingdoms_tag%` that can be used in different places where a compact name is preferred.
**Options:**
* `<name>` Supports color codes and must follow the rules specified in `config.yml` -> `kingdoms-tag` There also some special keyword such as `remove` to completely remove this lore.

___
##### `/k home`
Teleport to your kingdom's home. Moving or getting damaged during the teleportation, will cancel it.\
Once you make a new kingdom, the plugin will automatically set your home at where you're standing if the land was automatically claimed successfully.

___
##### `/k sethome`
**Syntax:** `/k sethome [center/centerAxis/centerDirection]`\
Sets your kingdom home at your location. You need to have `SET_HOME` kingdom permission to use this command. Your kingdom home is probably already set after you create your kingdom.\
**Options:**
* `[Safe Options]`
  * `centerDirection` Center the player pitch and yaw.
  * `centerAxis` Centers the player xyz block axis.
  * `center` Centers both player xyz block axis and player yaw and pitch (direction).

___
##### `/k unsethome`
Removes your kingdom home. You need to have `SET_HOME` kingdom permission to use this command.

___
##### `/k nexus`
**Syntax:** `/k nexus [open/remove]`\
Changes your kingdom [nexus](https://github.com/CryptoMorin/KingdomsX/wiki/Introductions#nexus) location. You need to have `NEXUS` kingdom permission to use this command.\
**Options:**
* `[open/remove]`
  * `open` If you have the permission, you can open your nexus remotely.
  * `remove` Remove your kingdom's nexus remotely. You may want to check `nexus` -> `allow-removal` option in `config`.

___
##### `/k bank`
**Syntax:** `/k bank <deposit/withdraw> <amount>`
Put or take money from your kingdom. Kingdom banks are used for taxes.
You need to have `WITHDRAW` permission to take money from your kingdom's bank.\
**Options:**
* `<deposit/withdraw>` Whether you want to put or take money.
* `<amount>` The amount of money to take from or put to your account.

___
##### `/k resourcepoints`
**Syntax:** `/k resourcepoints <deposit/withdraw/transfer/converter> [kingdom/nation] <amount>`
Put, take or transfer resource points from your kingdom.
You need to have `WITHDRAW` permission to take or transfer resource points.\
**Options:**
* `<deposit/withdraw/transfer>`
  * `deposit` Convert your money to resource points.
  * `withdraw` Convert your kingdom's resource points to money.
  * `transfer` Transfer your kingdom's resource points to your nation's and vice versa.
  * `converter` Opens the resource point converter GUI from the nexus remotely.
* `[kingdom/nation]`
  * `kingdom` Transfer resource points to your kingdom from your nation.
  * `nation` Transfer resource points to your nation from your kingdom.
* `<amount>` The amount of resource points.

___
##### `/k sell`
Sell a kingdom item with the price specified in the config for resource points.

___
##### `/k promote <player>`
Promote a player in your kingdom to a lower priority rank.\
**Options:**
* `<player>` The player to promote.

___
##### `/k ally/truce/enemy <kingdom>`
Send a request to a kingdom to change your relationship status with them.\
**Options:**
* `<kingdom>` The kingdom to request the relation.

___
##### `/k revoke <kingdom>`
Revoke your relationship with a kingdom.\
**Options:**
* `<kingdom>` The kingdom to revoke relations with.

___
##### `/k demote <player>`
Demote a player in your kingdom to a higher priority rank.\
**Options:**
* `<player>` The player to demote.

___
##### `/k pvp`
By default, you can't PvP with your own kingdom members and allies due to [relations](https://github.com/CryptoMorin/KingdomsX/wiki/Introduction#relations) attributes.\
What this command does is only allow you to PvP these players that you normally can't.\
If you don't have a kingdom, it'll only have effect when a kingdom set their PvP relation attribute for Naturals to false.

**Note:** Both players need to have this enabled for it work. That basically means you can PvP anyone that has this enabled.\
**Note:** This does not allow PvP if another plugin prevents it. For example, it does not work if WorldGuard's PvP flag is denied.

___
##### `/k top`
View the top ranking kingdoms with the highest mights.

___
##### `/k teleport`
If you're under attack by another kingdom, use this command to teleport to the champion. Moving or getting damaged during the teleportation, will cancel it.\
This will teleport you to where the invasion was **started** to avoid getting stuck in traps.

___
##### `/k map`
**Syntax:** `/k map [ auto | reset | height] [width]`\
Show the map for your current location or change its settings. You can also claim lands from the map.\
**Options:**
* `[auto/reset/height]`
  * `auto` When you go from a land to another land, the map will automatically update.
  * `reset` Reset your map's height and width to the default size.
  * `height` Set your map's height.
* `[width]` Set your map's width.

___
##### `/k broadcast <message>`
Broadcast a message to all your kingdom members. You need to have `BROADCAST` kingdom permission to use this.
This broadcast will also play a sound to the members.

**Options:**
* `<message>` The message to broadcast. Supports color codes.

___
##### `/k chat <channel> [message]`
Change your current chat channel.\
**Options:**
* `<channel>` The channel to switch to. Can be `Nation (n)`, `Kingdom (k)`, `Ally (a)` and `Global (g)`
* `[message]` Send a message to this channel without switching your main channel.

___
##### `/k disband`
Disbands your kingdom and all the lands and members will be lost. Only the kingdom king can do this.

___
##### `/k donate <kingdom> <amount>`
Donate resource points to another kingdom. You need to have `WITHDRAW` kingdom permission to use this.\
**Options:**
* `<kingdom>` The kingdom that you want to donate resource points to.
* `<amount>` The amount of resource points you want to donate.

___
##### `/k fly`
Toggle kingdoms flight. You need to have `FLY` kingdom permission to use this. This will also disable fly if you want to toggle fly from other plugins too.\
This will get disabled by the following things:
* If you get close to someone with `fly` attribute (by default only `enemies` if the person in the kingdom didn't change their relation attributes.)
* If you go to an unclaimed land or a land that the kingdom doesn't allow `fly` attribute for your relation.
* If a player damages you even if the first scenario above is not happening.

Things that prevent kingdom flight from being disabled:
* Getting close to a player without a kingdom.
* Getting close to a player that has [/k sneak](https://github.com/CryptoMorin/KingdomsX/wiki/Commands#k-sneak) on.
* Getting damaged by natural causes.
* When in admin mode.
* When you are in creative or spectator mode.
* When the nearby enemies are in creative or spectator mode.
* If you're op or have one of the kingdom flight bypass [permissions](https://github.com/CryptoMorin/KingdomsX/wiki/Permissions#other-permissions).

Your flight will not be disabled instantly by default, you'll be given a few seconds before returning and if you fail to do this or do this but instantly go again, your flight will be disabled.

___
##### `/k sneak`
Normally if you [/k fly](https://github.com/CryptoMorin/KingdomsX/wiki/Commands#k-fly) around a player that you're not friendly with, your flight will get disabled.\
Now if that player enables `/k sneak`, that won't happen again for any nearby players.\
It's like the [/k pvp](https://github.com/CryptoMorin/KingdomsX/wiki/Commands#k-pvp) version of kingdom flight.

___
##### `/k invade`
Invade another kingdom's land. You need to have `INVADE` kingdom permission to use this.

___
##### `/k kick <member>`
Kicks a member out of your kingdom. You need to have `KICK` kingdom permission to use this.\
**Options:**
* `<member>` The member in your kingdom that you want to kick.

___
##### `/k king <member>`
Transfers kingdom ownership to another member in your kingdom. This will announce a message to all the online kingdom members by default. There's also an option to announce it to all the online players.\
**Options:**
* `<member>` The member in your kingdom that you want to transfer the kingdom's ownership to.

___
##### `/k show [#KINGDOM/#PLAYER/kingdom/player] [kingdom/player]`
Shows detail about a kingdom. These details can be different whether you're an admin, a member of the kingdom, or an outsider.\
**Options:**
* `[#KINGDOM/#PLAYER/kingdom/player]`
  * `#KINGDOM` It's a special parameter used to indicate that the 2nd parameter that's going to be used, is referring to a kingdom name.
  * `#PLAYER` It's a special parameter used to indicate that the 2nd parameter that's going to be used, is referring to a player name.
  * `kingdom/player` If the 1st parameter is not one of above, it'll first look for a kingdom named after the 1st parameter, if it couldn't find it, it'll look for a player name.
* `[kingdom/player]` Only works if the 1st parameter is `#KINGDOM` or `#PLAYER` It'll look for the specific element based on the first parameter.

___
##### `/k surrender`
Surrender during an invasion. If you're invading a kingdom and you surrender, the champion will despawn and the land owner will not change. If you're under attack and surrender, the champion will despawn and the attackers will get the land. You need to have `SURRENDER` kingdom permission for this to work.

___
##### `/k tradable`
Shows a list of special items that can give you a specific amount of resource points for each item.

___
##### `/k visualize`
Settings related to land visualizers and indicators.
If no argument is specified, this will show the land indicators and the title of the kingdom.
If the player has `kingdoms.command.visualize.details` permission, it'll also show almost every detail associated with this land.

<br>

**Arguments:**
######  `/k visualize toggle`
Toggle land indicators when you go from a land to another.

######  `/k visualize permanent`
Permanently keep the land indicators. (The titles will stay go away)

######  `/k visualize markers <type>`
Set your land indicators markers type. The difference between this and the [F3+G Chunk Boundaries](https://minecraft.gamepedia.com/Debug_screen?section=6#More_debug-keys) is that this option shows the borders in a different way for each relation.\
**Options:**
  * `<type>` the markers type. These names are customizable in `claims.yml` config. The players need `kingdoms.markers.<type>` permission for these to work which are given by default.
    * `Default` The default markers type. The default markers type is `Blocks`, however if you use the default option and change the default markers method in `claims.yml` config, the player will also automatically use the new method.
    * `Blocks` The fake blocks shown in the corner of chunks.
    * `Horizontal` Horizontal fake particles that are displayed at the chunk borders.
    * `Vertical` Vertical fake particles that are displayed at the chunk borders.
