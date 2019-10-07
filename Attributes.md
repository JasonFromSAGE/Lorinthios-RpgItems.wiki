# Attributes #

Attributes are the base of the entire plugin. They can do anything from increasing health, to giving you critical change, or even stealing your enemies health! Attributes are added to items via modifications and provide the user with different effects and bonuses. 

The descriptions here are for base mechanics the plugin provides. If you mess with formulas.yml you will mess with how these attributes affect combat.

## List of Attributes ##

* Health - Increases max health
* Damage - Increases damage when attacking entities
* PvEDamage - Increases damage against non-player entities
* PvPDamage - Increases damage against player entities
* Defense - Reduces incoming damage from entities
* PvEDefense - Reduces incoming damage from non-player entities
* PvPDefense - Reduces incoming damage from player entities
* CriticalChance - Provides a chance for users to deal critical damage (base 150% damage)
* CriticalDamage - Provides an increase to critical modifier (150% + CriticalDamage)
* DodgeChance - Provides a chance to negate damage
* BlockChance - Provides a chance to reduce damage by a flat amount
* BlockDamage - Reduces incoming damage when block takes effect
* MovementSpeed - Increases player movement speed
* Penetration - Reduces targets defense (or increases damage by a percentage)
* AttackSpeed - Increases player attack speed (not implemented)
* Vampirism - Provides a percentage of outgoing damage to heal the attacker
* Accuracy - Reduces chance for target to dodge
* BurnChance - Provides a chance to burn your target
* BurnDamage - increases burn damage when burn takes effect
* PoisonChance - Provides a chance to poison your target (custom poison deals damage to all entities including zombies)
* PoisonDamage - Increases poison damage done to target
* EXPGain - Increase EXP gain. This works with Heroes as well, but it can also work without it.

### Heroes Specific ###

There are additional attributes added that work with the plugin Heroes. These are listed below, if you have a question about these attributes please look at Heroes documentation.

* Mana
* ManaRegeneration
* Stamina
* StaminaRegeneration
* Strength
* Constitution
* Endurance
* Dexterity
* Intellect
* Wisdom
* Charisma

## Configuration Part 1 (attributes.yml) ##
The attributes.yml allows you to enable or disable attributes. If an attribute is disabled, it will not function even if you were to manually add it to an item with an in-game lore editor.
Example configuration for reference
```
  Health:
    Enabled: true
    Display: '&aHealth'
    DisplayMaterial: COOKED_BEEF
    DefaultValue: 0.0
    IsDecimal: false
    IsPercent: false
```

Each attribute has an id, in this case 'Health'. **This id cannot be changed or it will break the health attribute in the plugin**. 

To disable an attribute use **Enabled: false**

* Enabled: (true/false) determines if the attribute is used in the plugin
* Display: (string) the way the attribute is displayed on an item when generated and also when reading an item
* DisplayMaterial: ([material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)) - The material of this attribute used in /lri stats
* DefaultValue: (decimal) What are the default stats you want players / entities to have? 
* IsDecimal: (true/false) Do you want stats to be flat integers or decimals?
* IsPercent: (true/false) Displays a % after the value in the lore and changes how some attributes act
Note: IsPercent namely affects MovementSpeed and Health. Other values are handled as a percentage in formulas.yml. It can still be customized for aesthetic reasons though.

## Configuration Part 2 (modifications.yml) ##
Once you decide what attributes you want enabled in the attributes.yml and you configure their basic settings, you can create your actual stats in the modifications.yml.
The first thing you'll see in the modifications.yml is your level settings. This determines what the maxmimum level for an item is.
```yml
Config:
  MinimumLevel: 0
  MaximumLevel: 50
  MaximumItemLevel: 100
```
Item level can go higher than level. If your max level is 50 like the above example, and you try to generate an item of level 51, the item will come out as level 50 with an item level of 51. You can see what this looks like in the [display](https://github.com/JasonFromSAGE/Lorinthios-RpgItems/wiki/Customizing-How-Items-Look) page. If you generate an item below the max level, it will only have a level, not an item level.

The next part you will see is where you can define how stats scale. Lets look at health for an example:
```yml
Healthy1:
  StartLevel: 1
  EndLevel: 10
  Prefix: 'Minor Healthy'
  Suffix: 'of Minor Health'
  CanDuplicate: true
  Attributes:
    Health: 1.0-2.0
Healthy2:
  StartLevel: 10
  EndLevel: 20
  Prefix: 'Healthy'
  Suffix: 'of Health'
  CanDuplicate: true
  Attributes:
    Health: 2.0-4.0
```
Here, you see that we have defined Healthy1 has the health stat for items level 1-10. That means if an item is level 1-9, it will use the prefix Minor Healthy, the suffix of Minor Health, and it will be between 1 and 2 health. The CanDuplicate line means that if you have items that generate more than one stat on them, if CanDuplicate is true, you can get health twice. In this scenario, a level 1 item would have 2-4 health if it generated with 2x Healthy1 (1-2 health). The two stats would merge, so it would display, for example, Health - 4, rather than two lines of Health - 2 on the item. If CanDuplicate is false, you cannot get Healthy1 twice on the same item.

Once we hit level 10, Healthy2 kicks in instead. Items level 10-19 will have the prefix, suffix, and stat range set in Healthy2.

Note that StartLevel is inclusive and EndLevel is exclusive. So Healthy1 starts at level 1, which means level 1 items use Healthy1, but it ends at level 10, which means level 10 items do NOT use Healthy1. If you wanted level 10 items to also use healthy1, you would need to set EndLevel to 11.