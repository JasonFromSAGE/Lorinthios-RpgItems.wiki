# Customizing How Items Look
The file that is responsible for customizing how items will look when they generate is the display.yml. Below is an explanation of all the options in display.yml with their default values. For a visual example, please see the bottom of the page. 

**ItemGlow: true**

This determines whether items will have a glow effect (an outline that can be seen through walls) when dropped on the ground. If enabled, the glow color will match the color of the rarity! If the legendary rarity is orange, items will glow orange. For a list of available color codes, see [this page](https://www.digminecraft.com/lists/color_list_pc.php).

**ShowDroppedItemNames: Named**

This determines whether items will show their names (like a named mob) when dropped on the ground. Options include All (all items show their names), Named (only named items show their names), and None. This requires the plugin LangUtils!

**ItemDroppedNameLocale: 'en_us'**

This determines what locale LangUtils will use for the names.

**Name: '{rarityColor}{prefix} {name} {suffix}'**

When items generate, this determines what their name will look like. You can remove any of these variables if you wish.

Variables: 
1. {rarityColor}: this will grab the color of a rarity (set in rarity.yml) and make items of that rarity use that color for their names. If legendary rarity is orange, legendary items will have orange names.
2. {prefix}: Every stat has a prefix and a suffix. If you include the {prefix} variable, generated items will have the prefix set in modifications.yml as the first part of their name.
3. {name}: this will choose a random name from names.yml. You can set the pool of names to choose from for each type of item.
4. {suffix}: this works just like prefix, but comes at the end.

**Level: '&6Level: &e{level}'**

This determines how the item will display what level it is. It is a line of lore on the item.

**iLevel: '&eiLevel: &e{ilevel}'**

For items that go beyond the max level (if enabled), this determines how the item will display what item level it is. It is a line of lore on the item.

**Durability: '&3Durability: {durability}'**

If custom durability is enabled, this determines how the item will show its durability. It is a line of lore on the item.

**DurabilitySeperator: ' / '**

What will the separator for durability look like? (Ex: Durability: 300 / 540, / is the separator.)

**Rarity: '&7Rarity: {rarity}'**

What will the rarity display look like?

**Consumable: '&8[Consumable: {consumable}]'**

For consumables, what will their name look like?

**AttributeSeperator: ' - '**

Works just like the durability separator. (Ex: Health - 5 means the item gives 5 extra HP, "-" is the separator.)

**RemoveVanillaAttributes: true**

Should vanilla attributes be removed? If this is true, the actual vanilla values are removed, so for instance, a diamond sword, wooden sword, and stone sword will all do one damage without LRI stats, just like if you hit with your hand. Armor also becomes useless. It is useful if you only want LRI stats determining these things.

**HealthScale:

**Enabled: true**

Is this feature enabled at all? (True/False)

**Scale: 20**

If you give players a lot of health, the amount of hearts they have can get out of hand. This can scale their hearts down to a reasonable level, so each heart is worth more.

**Activation: Greater**

Should the scale always be active, (Always), or only active once you have more hearts than the scale (Greater)

## Visual Example:
![Example Item](https://i.imgur.com/wYCbML5.png)