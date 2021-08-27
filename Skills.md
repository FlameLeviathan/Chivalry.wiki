# Overview

# Stats
There are 6 different stats that are upgraded through skills:

## **Health**

Health increases the max HP of the player.

* Adds a AttributeModifier to Attribute.GENERIC\_MAX\_HEATLH
* Applied on PlayerJoinEvent, health stat changes, and config reloads
* How Health is calculated based on stat level:
  * `Attribute.GENERIC_MAX_HEALTH = 20.0 + (Stat.HEALTH * Setting.HEALTH_MODIFIER)`
  * Where Stat.HEALTH is the Health Stat Level visible with /stats and Setting.HEALTH\_MODIFIER is the config option "health.modifier" \(Default value 0.5\)
  * A "health.modifier" of 1.0 means that every Health Stat Level increases player HP by 1.0
* **Health Scaling:**
  * If "health.health-scaling" is set to true, the amount of hearts displays on the player's screen is affected by their max health, preventing a player's health from blocking their entire screen. This means that the amount of hearts the player sees will not be 1 heart = 2 HP if their health is greater than 20.0
  * Health scaling caps at a maximum of 2 full rows of hearts
* **HP Indicator Scaling**
  * Changed through config option "health.hp-indicator-scaling"
  * HP Indicator Scaling is the amount the player's raw attribute health should be multiplied by to get the displayed HP on the action bar.
  * The default value of 5 makes it so that 20.0 raw HP = 100 Displayed Action Bar HP
* See the [Health page](https://wiki.aurelium.dev/skills/stats/health) for more detailed information

## **Strength**

Strength increases the damage a player does in attacks

* Strength is applied on EntityDamageByEntityEvent
* How damage is calculated from strength:
  * `Damage = InitialDamage + (Stat.STRENGTH * Setting.STRENGTH_MODIFIER)`
  * Where Stat.Strength is the Strength Stat Level visible with /stats and Setting.STRENGTH\_MODIFIER is the config option "strength.modifier" \(Default value 0.1\)
* If use-percent is set to true:
  * `Damage = InitialDamage * (1 + (Stat.STRENGTH * Setting.STRENGTH_MODIFIER) / 100)`

## **Toughness**

Toughness decreases the damage dealt by enemy attacks

* Toughness is applied on EntityDamageEvent
* How Toughness is calculated:
  * `Damage = OriginalDamage * (1 - (-1 * (1.01)^(-1 * Stat.TOUGHNESS * Setting.TOUGHNESS_MODIFIER) + 1))`
  * Where Stat.Toughness is the Toughness Stat Level visible with /stats and Setting.Toughness\_MODIFIER is the config option "toughness.new-modifier" \(Default value 1\)

## **Regeneration**

Regeneration increases the natural regeneration rate

* Two options: _Vanilla_ or _Custom_
* **Vanilla**
  * Used when "regeneration.custom-regen-mechanics" is set to false
  * Changes the amount regenerated on EntityRegainHealthEvent if regain reason equals RegainReason.SATIATED
  * If player saturation is greater than 0:
    * `AmountRegenerated = VanillaAmount + (Stat.REGENRATION * Setting.SATURATED_MODIFIER)`
    * Where Stat.REGENERATION is the Stat Level and Setting.SATURATED\_MODIFIER is the config option "regeneration.saturated-modifier" \(Default value 0.05\)
  * If player hunger is full \(20\) but saturation = 0:
    * `AmountRegenerated = VanillaAmount + (Stat.REGENRATION * Setting.HUNGER_FULL_MODIFIER)`
    * Where Stat.REGENERATION is the Stat Level and Setting.HUNGER\_FULL\_MODIFIER is the config option "regeneration.hunger-full-modifier" \(Default value 0.025\)
  * If player hunger is greater than 14 but not full:
    * `AmountRegenerated = VanillaAmount + (Stat.REGENRATION * Setting.HUNGER_ALMOST_FULL_MODIFIER)`
    * Where Stat.REGENERATION is the Stat Level and Setting.HUNGER\_ALMOST\_FULL\_MODIFIER is the config option "regeneration.hunger-almost-full-modifier" \(Default value 0.025\)
* **Custom**
  * Used when "regeneration.custom-regen-mechanics" is set to true
  * Non-saturated regen:
    * Applied every Setting.HUNGER\_DELAY ticks \("regeneration.custom-regen-options.hunger-delay", Default 60\)
    * If player hunger is full \(20\):
      * `AmountRegenerated = Setting.BASE_REGEN + (Stat.REGENERATION * Setting.HUNGER_FULL_MODIFIER`
      * Where Setting.BASE\_REGEN is config option "regeneration.base-regen" \(Default value 1\)
    * If player hunger is greater than 14 but not full:
      * `AmountRegenerated = Setting.BASE_REGEN + (Stat.REGENERATION * Setting.HUNGER_ALMOST_FULL_MODIFIER`
  * Saturated regen:
    * Applied every Setting.SATURATED\_DELAY ticks \("regeneration.custom-regen-options.hunger-delay", Default 20\)
    * `AmountRegenerated = Setting.BASE_REGEN + (Stat.REGENERATION * Setting.SATURATED_MODIFIER`
    * Where Setting.SATURATED\_MODIFIER is config option "regeneration.saturated-modifier" \(Default value 0.05\)
  * Changes to Setting.SATURATED\_DELAY and Setting.HUNGER\_DELAY will only take effect on server restart

## **Luck**

Increase Luck attribute \(better chest and fishing loot\) and chance for double drops

* Modifies Attribute.GENERIC\_LUCK
* `Luck = Stat.LUCK * Setting.LUCK_MODIFIER`
* Setting.LUCK\_MODIFIER is config option "luck.modifier" \(Default value 0.1\)
* Applied on PlayerJoinEvent, luck stat changes, and config reloads
* Chance to give double drops when breaking certain blocks
  * Includes stone, cobblestone, sand, dirt, gravel, grass\_block, andesite, diorite, and granite
  * `% Chance = Stat.LUCK * Setting.DOUBLE_DROP_MODIFIER * 100`
  * Setting.DOUBLE\_DROP\_MODIFIER is config option "luck.double-drop-modifier" \(Default value 0.005\)
  * Maxes out at a chance of Setting.DOUBLE\_DROP\_PERCENT\_MAX \("luck.double-drop-percent-max", default value 100\)

## **Wisdom**

Increases experience gained from any source and decreases anvil costs

* `ExperienceGained = InitialExperience * (1 + (Stat.WISDOM * Setting.EXPERIENCE_MODIFIER))`
* Setting.EXPERIENCE\_MODIFIER is config option "wisdom.experience-modifier" \(Default value 0.01\)
* `NewCost = OriginalCost * (1 - (-1 * 1.025^(-1 * Stat.WISDOM * Setting.ANVIL_COST_MODIFIER) + 1))`
* Setting.ANVIL\_COST\_MODIFIER is config option "wisdom.anvil-cost-modifier" \(Default value 0.25\)

# Mana Abilities

## What are mana abilities?

Mana Abilities are a special type of ability that costs mana to use and are active, meaning they require the player to activate or use. Currently, this is the primary use of mana. Mana Abilities are by default unlocked at level 7 of that skill and increase in level every 7 levels \(This is configurable\). Level increases can change duration/power, cooldown, and mana cost. \(These are all configurable in abilities\_config.yml\)

Using Mana Abilities will give Sorcery XP.

## How do players see Mana Abilities?

Mana Abilities are not visible in the main skills menu until the player unlocks it at level 7. After unlocking it, hovering over the skill item will show the mana ability name, level, duration/power, cooldown, and mana cost. Players can see mana abilities they haven't unlocked yet in the level progression menu at levels of a multiple of 7. Those items will display a description of the mana ability and the duration/power of it at that particular level.

## List of mana abilities

**Replenish \(Farming\)** - Replants crops automatically for a certain duration. Right-click with a hoe and break a crop to activate. Works with wheat, carrots, potatoes, nether wart, and beetroot.

**Treecapitator \(Foraging\)** - Breaks entire trees instantly for a certain duration. Right-click with an axe and break a log to activate. Works best with oak, birch, and spruce trees \(One block wide\). The algorithm is not final and will be improved later on to work perfectly with all tree types.

**Speed Mine \(Mining\)** - Gives Haste 10 for a certain duration. Right-click with a pickaxe and break stone or an ore to activate.

**Sharp Hook \(Fishing\)** - Deal damage to a hooked entity when left-clicking with a fishing rod'

**Terraform \(Excavation\)** - Break blocks instantly in a 4 block radius in the same layer when digging. You must use a shovel and extra blocks broken must be the same type and in a single connected vein. Right click shovel and dig block to activate.

**Charged Shot \(Archery\)** - Arrows you shoot will deal more damage based on how far the bow was pulled back, consuming mana in the process. Does more damage per mana consumed. Left click a bow to toggle charged shot mode.

**Absorption \(Defense\)** - Incoming damage will decrease mana by 2x Minecraft damage instead of your health. Mana will not regenerate while Absorption is active. Left click shield and take damage to activate.

**Lightning Blade \(Fighting\)** - Increases attack speed by _% for_  seconds. Right click sword and attack mob to activate.
