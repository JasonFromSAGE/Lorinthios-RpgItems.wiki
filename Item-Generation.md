# Item Generation #

### What is Item Generation? ###

Item generation is a way for you to naturally generate items that drop from mobs on your server. You can make it so mobs drop various rarities of items with randomly generated stats, and configure it to your hearts content. There are a few different configuration files responsible for making this happen, so they will be explained below one by one.

**To see what stats are available, see the [attributes](https://github.com/JasonFromSAGE/Lorinthios-RpgItems/wiki/Attributes) page.**

**To see how to customize what generated items look like, see the [display](https://github.com/JasonFromSAGE/Lorinthios-RpgItems/wiki/Customizing-How-Items-Look) page.**

Note: This page covers natural item generation. To generate a random item using commands, use /lri gen [level] [rarity] [hand]. To create custom, fine tuned items by hand, lore editor plugins will work. Simply give items the appropriate lore manually, but make sure you follow proper formatting. The [display](https://github.com/JasonFromSAGE/Lorinthios-RpgItems/wiki/Customizing-How-Items-Look) page has an example item for formatting reference.

### Part 1: Determining what items can generate with stats (itemgeneration.yml)
The itemgeneration.yml is the master list of what items can generate with stats. You can fine tune how items generate in the rarity.yml which will be covered further down, but any items you want to be able to generate with stats must first be in this list. Items you want to be classified as weapons go in the WeaponList, and items you want to be classified as Armor go in the ArmorList. For vanilla items, use the item's ID (example: Wooden Sword = WOOD_SWORD). For items using custom textures, use 'ID:Durability' (Example: '276:1').

Below is an example of the formatting:
```yml
WeaponList:
- WOOD_SWORD
- STONE_AXE
- '276:1'
ArmorList:
- LEATHER_HELMET
- LEATHER_CHESTPLATE
- LEATHER_LEGGINGS
- LEATHER_BOOTS
```

### Part 2.1: Setting up what items generate with what rarities (rarity.yml)
After filling out the master list of eligible items in the itemgeneration.yml, the next stop is the rarity.yml. Below is an example rarity tier with comments below each line explaining what the line above does:
```yml
  Common:
  #This determines the name of the tier
    Display: 'Common'
    #This is what the item will say in the line of lore displaying rarity.
    #See the display page for more information on this.
    ColorCode: '&7'
    #This sets the color of the tier. For a list of minecraft color codes, see digminecraft.com/lists/color_list_pc.php.
    #Items of this tier will generate with names of this color. See the display page for more information on this.
    Modifications: 1
    #This sets the number of modifications, or stats, an item of this tier can have. In this case, common items could not
    #generate with more than one stat. Note that if your modification has two parts (EX: Critical having both Critical
    #Chance and Critical Damage, both of those count as one stat together.
    AttributeMultiplier: 1.0
    #This can be used to make rarities stronger. If you set this to 1.0, the stats will be pulled from modifications.yml
    #and be applied based on what you allow for any given level. So if you set it so that level 10 items can have between
    #5% and 10% dodge chance, if the Multiplier is 1.0, a level 10 item with dodge will have between 5% and 10%. If you 
    #set the multiplier to 1.5 for instance, all stats will be multiplied by 1.5x before being applied. In the above
    #example, a level 10 item with a Multiplier of 1.5 would spawn with 7.5%-15% dodge chance, instead of 5%-10%, as the
    #minimum would be (5 x 1.5)% and maximum would be (10 x 1.5)%. For more information on attributes/modifications, see
    #the attributes page.
    Materials:
    - WOOD_SWORD
    #Finally, in the Materials section, you list the materials you want to be able to generate in any given tier. If you
    #wanted WOOD_SWORDS to only be common items, put it in the common tier and nothing else. 
```
### Part 2.2: Rarity drop chances and crafting (rarity.yml)
The rarity.yml also contains drop chances for your various rarities, as well as controls what happens if you craft items.
This is explained below with comments:
```yml
RarityChance:
  MobDrops:
  #When a mob drops an item, the Rarity Chance determines what tier it is. This does NOT determine the chance for a mob to
  #drop an item. It determines what rarity an item will be once it is dropped, based on what level it is and the chances
  #you set for that level.
    1:
    #This section sets rarity chances for level 1 through 19. The next entry below is 20, so level 20+ is set by that
    #section instead.
      Common: 200 #(200/337 = 59.3%)
      Uncommon: 90 #(90/337 = 26.7%)
      Rare: 30 #(30/337 = 8.9%)
      Epic: 15 #(15/337 = 4.5%)
      Legendary: 2 #(2/337 = 0.6%)
      #200 + 90 + 30 + 15 + 2 = 337. Divide each weight (ex. 200 for Common) by the total (337) to get the percent chance
      #of dropping. If you prefer using an easy percent system, make your weights add up to 100. See the example below.
      #In this case, if a mob between level 1 and 19 drops an item, there is a 59.3% chance that item will be Common,
      #a 26.7% chance it will be Uncommon, and so on.
    20:
    #This section determines rarity chances for level 20+. Since there are no more entries after 20 for the Mob Section,
    #it will determine from 20 to infinity.
      Common: 40 #(40/100 = 40%)
      Uncommon: 30 #(30/100 = 30%)
      Rare: 15 #(15/100 = 15%)
      Epic: 10 #(10/100 = 10%)
      Legendary: 5 #(5/100 = 5%)
      #In this case, if a mob level 20 or higher drops an item, there is a 40% chance it will be Common, 30% chance 
      #Uncommon, and so on
  Crafted:
  #This section works exactly the same way as the Mob section but determines rarity chances for items you craft, rather
  #than ones mobs drop.
    1:
      Common: 200 #(200/220 = 90.9%)
      Uncommon: 20 #(20/220 = 9.09%)
```
Note that the levels of items depend on the level of mobs that drop them. This works with LorinthsRPGMobs or MythicMobs, and is set in config.yml with "MonsterLevelHook." Crafted items depend on the player's level who crafts then. You can set what plugin determines player level with the "LevelHook" option in the config.yml. Current options include Vanilla, BuiltIn, Heroes, BattleStats, and SkillAPI. Vanilla uses Minecraft experience/levels. BuiltIn uses the experience.yml. The rest are other plugins.

### Part 3: Drop Chances (and MythicDrops support)
In the previous section, it was noted that RarityChance determines the rarity of a dropped item, but does NOT determine its drop chance. To do that, we need to go to the loot.yml. Below is a copy of the loot.yml with explanations as comments.
```yml
Debug: false
#This is used to log death events and track loot changes by event priority. You should probably leave this false.
RpgItemsDropChances:
#This section determines drop chances for items generated by LorinthsRPGItems.
  1: 10.0
  #Level 1 mobs have a 10% chance to drop an item. Again, what rarity that will be is determined in rarity.yml, covered
  #earlier. Because the next entry is 20, mobs level 1 to 19 will all use this drop chance.
  20: 9.5
  #Mobs level 20-39 will use this drop chance (9.5%).
  40: 9.0
  #Mobs level 40 and up will use this drop chance (9%).
MythicDropsTierChances:
#If you are using MythicDrops and wish for mobs to drop MythicDrops tiers, that is what this section is for.
  Enabled: false
  #Set enabled to true if you want to drop MythicDrop tiers based on Mob Level.
  1:
    DropChance: 10.0%
    Tier0: 80.0%
    Tier1: 20.0%
  #Just like the previous section, this means that a mob level 1 to 9 (because the next entry is 10) has a 10% chance to
  #drop a MythicDrops item. If it does drop an item, there is an 80% chance that item will be Tier0, and a 20% chance
  #that item will be Tier1.
  10:
    DropChance: 10.0%
    Tier0: 10.0%
    Tier1: 80.0%
    Tier2: 10.0%
  #Ensure the Tier chances add up to 100.
MythicDropsCustomItems:
#If you want to drop custom items from MythicDrops, you configure that here.
  Enabled: false
  #Set Enabled to true for this feature to work.
  1:
    DropChance: 10.0%
    Drops:
      ring1: 60%
      ring2: 40%
  #This works just like the previous section. The list under Drops should be formatted customItemID: percentChance, just
  #like the rings in the example.
```

### Part 4: Innate and blacklisted attributes (materials.yml)
You may decide that you want certain stats to only generate on certain items, for instance you only want health on armor, or only want critical chance on swords. You may also decide you want all diamond swords to naturally give you some extra
damage irregardless of what stats they generate with. To accomplish either of these tasks, you use the materials.yml.
Let us take a look at an example below:
```yml
Weapon:
  Wood:
    1:
      Damage: 3.0-4.0
    20:
      Damage: 5.0-10.0
Armor:
  Leather:
    1:
      Defense: 3.0-5.0
      MovementSpeed: 1.0-3.0
Custom:
  '276:1':
    1:
      Damage: 10.0-12.0
```
In this example, wooden swords always give an extra 3-4 damage no matter what their stats are until level 20, where they give an extra 5-10 instead. Leather Armor always gives 3-5 defense and 1-3 movement speed. Since no other levels are set, those values will be used no matter what the item level is. For custom textured items, use the custom section as the example shows.
Below the innate stats section is the blacklist. See the example below for how to use it.
```yml
AttributeBlacklist:
  Sword:
    - PvPDefense
    - PvEDefense
  WOODEN_SWORD:
    - Health
```
In this case, Swords will never generate with PvP Defense or PvE Defense, as those are blacklisted for swords. Wooden Swords in particular will _also_ never generate with Health, as it gets both the Sword and the unique WOODEN_SWORD blacklists.

With that, you are ready to generate items! Once again, to see available stats, see the [attributes](https://github.com/JasonFromSAGE/Lorinthios-RpgItems/wiki/Attributes) page. To see how to customize how items look, see the [display](https://github.com/JasonFromSAGE/Lorinthios-RpgItems/wiki/Customizing-How-Items-Look) page.