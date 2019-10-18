# Setting up the Level System

## Part 1: Choosing your Level System (config.yml)
The first and simplest part of setting up the level system is simply choosing what system you would like to use. This is done via the first option in the config.yml:
```yml
LevelHook: BuiltIn
```
The available options are Vanilla, BuiltIn, Heroes, BattleStats, and SkillAPI. Vanilla will use vanilla Minecraft player experience to determine player level. BuiltIn is the solution built into the plugin, and it can be further customized in the experience.yml, which will be covered shortly. BattleStats, SkillAPI, and Heroes are all other plugins that can be used to determine LorinthsRPGItems levels.

## Part 2.1: What Determines Monster Experience (experience.yml)
The first option in the experience.yml configures how monsters will drop exp.
```yml
MonsterExperienceHook: BuiltIn
```
The available options for MonsterExperienceHook are:
None - Monster experience is disabled.
Vanilla - Monster experience is vanilla. This option Will work with most plugins that change dropped experience.
LorinthsRpgMobs - If you use LorinthsRPGMobs, this will use the monster experience defined in that plugin.
BuiltIn - This will use the experience settings defined later in this file.

## Part 2.2: Basic Setup For The BuiltIn Level System (experience.yml)
**The rest of this page is ONLY relevant if you are using the BuiltIn option for levels or monster experience!**
If you are using the BuiltIn option, lets take a look at the next few options you'll want to configure.
```yml
PlayerExperienceMode: FORMULA
#This determines which mode the plugin will use to determine experience needed for the next level.
#So if you are level 23, for example, this will determine how much experience you need to get to 24.
#If set to FORMULA, it will use the formula given in the next option to determine exp needed to level up each time.
#If set to LEVEL_DEFINITIONS, you will be able to specify the exact amount of exp you want each level to require.
#If you set it to LEVEL_DEFINITIONS, the place where you define those amounts will be covered shortly.
PlayerLevelFormula: '(({level}-1) * 20.0) + 50.0'
#If you choose the FORMULA option in the previous setting, it will use this formula. It can be customized however you like.
ExperienceMessage: '&aYou gained &6{exp} &aexp!'
#This is the message the plugin will send when you gain experience.
LostExperienceMessage: '&cYou lost &6{exp}&c...'
#This is the message the plugin will send when you lose experience.
ExperienceMessageDelivery: 'ACTION_BAR'
#This determines how you will get the experience messages. The options are ACTION_BAR or CHAT. The action bar is right
#above your hotbar (where you keep your items).
LevelUpMessages:
- '&6Congrats &e{player_name}&6!'
- '&6You have leveled up!'
- '&6You are now level &e{level}'
#These are the messages it will send you when you level up.
LevelCap: 50
#Finally, this is the maximum level. Once players reach this level, they can no longer level up.
```
## Part 2.3: Level Definitions (experience.yml)
**If you decided to use LEVEL_DEFINITIONS rather than FORMULA in the top part of the experience.yml,** this section is where you will define how much experience you want each level to cost.
```yml
LevelExperienceDefinitions:
  1: 50
  2: 70
  3: 90
  4: 110
  5: 130
  6: 150
  7: 170
  8: 180
  9: 190
  10: 200
```
In this example, going from level 1 to 2 will cost 50 exp. Going from level 2 to 3 will cost 70. And going from level 10 to 11 will cost 200. **If you use this option, you must set an experience amount for _every_ level up to your cap.**

## Part 2.4: Configuring Monster Experience (experience.yml)
Now that you've set how much experience it takes to level up (either via FORMULA or LEVEL_DEFINITIONS), you'll want to configure how players actually _get_ that experience. **This part is only relevant if you are using BuiltIn for MonsterExperienceHook!**
```yml
ExperienceRewards:
  CREEPER: 5
  WITHER_SKELETON: 8-12
```
This part is pretty self-explanatory, so I only provided some basic formatting examples above. Simply list the name of the mob and the experience you want it to drop in the format above. You can set a specific value, like 5, or a range of values, like 8-12. If you set a range, the mob will drop a random amount of exp with the minimum being 8 and maximum being 12.

## Part 2.5: Level-up Events (experience.yml)
If you want something special to happen when players hit level milestones, or even when they just level up in general, you can set commands to be run on level up here.
```yml
  10:
  - "console:say {player} just hit level {level}!"
```
In this example, upon reaching level 10, console will run the command "say {player} just hit {level}!" This would broadcast to everyone on the server that {player} just hit {level}. The placeholder {player} will be replaced with the player's name, and {level} will be replaced with their level. This example only runs at level 10, but you can make as many of these as you like, and the command can be anything. If the command starts with "console:" it will be run by console. If the command starts with "player:" it will be run by the player.

## Part 2.6: Passive Stats (experience.yml)
Finally, the last section in the experience.yml is the section for determining passive stats. Say you want level 10 players to get an additional 5 health for instance. You can accomplish that with Passive Stats. **These passive stats are in addition to any stats you get from gear.**
```yml
LevelPassiveStats:
  1:
    Health: 1
  2:
    Health: 2
  3:
    Health: 3
  4:
    Health: 4
  5:
    Health: 5
    Damage: 1
  10:
    Health: 10
    Damage: 2
```
In this example, level 1 players would get 1 additional health by default. At level 2, they would get 2 health. 3 at level 3, and 4 at level 4. At level 5, they would get 5 health and 1 damage, and it would remain that way until level 10. At level 10, they would get 10 health and 2 damage.

**It is important to note that it is not _adding_ the stats each time, it is replacing them.**
So if level 1 is 1 health and level 2 is 2 health, a level 2 player would not have 3 extra health (1 from 1 and 2 from 2), they would only have 2, which is what is set for level 2. It _sets_ the stats for each level, it does not add the stats to the ones from the previous level. It is also important to remember to include each stat each time.
```yml
  4:
    Health: 4
    Damage: 1
  5:
    Health: 5
```
**THE ABOVE IS AN EXAMPLE OF AN INCORRECT CONFIGURATION**

In the above example, the player would gain 4 health and 1 damage at level 4, but would LOSE that damage at level 5, since you did not include it at level 5.

With all of that completed, your level system should be set up!