# Combat log
Definition on how a combat log is built up can be found here: https://wowpedia.fandom.com/wiki/COMBAT_LOG_EVENT
I have also created a Google Spreadsheet where I dumped events while I was parsing them. It contains some odd events and what each of the fields mean: https://docs.google.com/spreadsheets/d/1c29opgEjattNw5Fxy31ATFA3G7iLQ0yAT3Fegb0ZihY/edit?usp=sharing

# Quick insight in how Keystone.guru saves routes
## Keystone.guru/MDT mapping cooperation
Keystone.guru currently works together with (the author of) MDT to have a uniform mapping across both projects. This prevents us from doing double work and provides the community with a consistent mapping. Any changes to the mapping will benefit from having 2 maintainers so changes are more likely to be picked up quicker than before.

While discussing how to approach this cooperation, we decided that MDT's mapping will be leading, since I already had the tools available to read an MDT mapping (for MDT import string functionality) so it'd be much less effort for me to adopt MDT's mapping rather than the other way around. 

## How does MDT mapping look like?
MDT keeps a list of NPCs with its details like name, (base) health, enemy forces, what spells does this NPC cast, is it fearable, stunnable, etc. It also keeps a list of "clones" which is effectively an enemy that you encounter in-game. Each enemy in-game is assigned an NPC. You may be fighting multiple enemies at once that use the same NPC data. Each of those enemies MDT calls a clone. Each clone contains an index (is this clone 1, 2, n), its location on the map, what floor it's on, what group number it's assigned and any patrol information.

Each mapping also contains information about the dungeon itself (count required for example), points of interest (graveyards, floor transition markers) etc. but that's out of scope for this page.

An example:
```
  [15] = {
    ["name"] = "Runic Protector";
    ["id"] = 184107;
    ["count"] = 25;
    ["health"] = 1582136;
    ["scale"] = 1;
    ["stealthDetect"] = true;
    ["displayId"] = 108686;
    ["creatureType"] = "Elemental";
    ["level"] = 70;
    ["spells"] = {
      [369327] = {
      };
      [369328] = {
      };
      [369335] = {
      };
      [369337] = {
      };
    };
    ["clones"] = {
      [1] = {
        ["x"] = 202.93238605545;
        ["y"] = -351.75513921907;
        ["g"] = 20;
        ["sublevel"] = 1;
        ["scale"] = 1.8;
      };
      [2] = {
        ["x"] = 167.1;
        ["y"] = -297.5;
        ["g"] = 22;
        ["sublevel"] = 1;
        ["scale"] = 1.8;
      };
    };
  };
```

## Keystone.guru Mapping Versions
A mapping version is exactly that - a snapshot of a mapping at a specific point in time. Mappings evolve over time as issues are found or Blizzard makes changes. I wanted to ensure that created routes by people would not change if we made changes in the mapping. That way people viewing an older route would still see the route the way it was intended rather than an updated version which may have messed it up.

A mapping version contains the following information:
* Floor switch information
* Enemies (MDT clones)
* Enemy packs (groups)
* Enemy patrols
* Map icons (such as the icons for certain usable items in the dungeon)
* Mountable areas (required for Simulationcraft string generation and delay calculation)
* Enemy forces (Enemy forces can change as Blizzard makes changes, we want the routes to remain consistent)

NPCs in itself are NOT fully versioned as that information isn't route critical. If the health of an enemy changes it doesn't affect any older routes.

Every time MDT changes the mapping, I run an importer to take that mapping and create a new mapping version. That mapping version is then committed as .json files to Keystone.guru's repository. When the site is updated, I delete all current mapping data from the database and re-seed it with data from the repository, including the new mapping version for that dungeon. Any routes not using the latest mapping version for the dungeon will now show a warning that the mapping version is out-of-date and they can upgrade routes and view what has actually changed themselves.

## Routes on Keystone.guru
Routes are built up of a list of kill zones (pulls) and their assigned enemies (MDT clones). Each enemy has a unique ID assigned to it. That ID is used internally in the mapping Javascript. Enemies are coupled to their respective pulls by NPC ID and clone index. Say that you pull 3 enemies, your pull will consist of the following data interally:

| id | npc_id | mdt_id (clone index) |
| --- | --- | --- |
| 1 | 12345 | 1 |
| 2 | 23456 | 5 |
| 3 | 87453 | 2 |

I used to couple the enemies to pulls using their internal ID, but that would make the mapping version upgrade process much more involved and error-prone. So I stepped away from that when I introduced the mapping versions. Now I simply change an ID for which mapping version to use and the route will simply render using that version instead - no other database changes are needed.

Routes furthermore contain info like icons and lines that were created but that's out of scope for this page.

# Filtering the combat log
Now that you know how a combat log is structured and how Keystone.guru uses a mapping version to create a route, we can move on how to filter a combat log so that Keystone.guru creates a route off of it. How it uses the resulting events to generate a route is out of scope for this page.

The full logic of how to properly filter a route can be found in file `Service/CombatLog/Models/CombatLogDungeonRouteFilter.php`. Parsing a combat log to events that I can read from is done in `Service/CombatLog/CombatLogService.php`. From this point on I will assume you have your own Combatlog parser and can read the events easily in your programming language of choice.

## Overview
Drilling down, a route is eventually built up of enemies that you pull and subsequently kill. As soon as you killed all enemies that you've engaged, you're out of combat and a new pull can be generated. In order for me to determine that, I need just a few events to generate a route.

* `COMBAT_LOG_VERSION` (optional): I check if advanced logging is enabled, if so I can't do anything. You can skip this if you do this check yourself.
* `MAP_CHANGE`: All `MAP_CHANGE` events that are fired in the combat log. That way I know what floor people are on. 
* `CHALLENGE_MODE_START`: Obvious - but I don't start parsing for combat events until I get this event. Allows me to know what dungeon is started, its level and affixes
* `CHALLENGE_MODE_END`: No explanation necessary.
* For each engaged *and killed/defeated enemy*
  * Either the absolute first combat log event that this enemy was sighted, OR the first melee hit from a player on this enemy OR the first time the enemy did a melee attack/spell cast. Details later.
  * Combat log that signals the death/defeat of an enemy. Can be either `UNIT_DIED`/`UNIT_DESTROYED`, but it can also be a damage event which caused an enemy's health to reach a certain threshold which signifies their defeat. Not all bosses/enemies actually die. I have a list of exceptions that I found. Details later
* All of these events must be sorted in chronological order

## Determining when an enemy is engaged
Source code available at `Service/CombatLog/Filters/CombatFilter.php`. While parsing a combat log one line at a time, I keep a few lists of enemies (their GUIDs).

* Valid NPC IDs: There's a bunch of NPCs that I don't care about and I don't want to see them. Mostly they are enemies that don't give count. I can supply a list of IDs for each dungeon.
* First enemy sightings: The absolute first time an Advanced Combat Log was triggered for this enemy. Usually this is the tank casting some spell to pull the enemy from range, but doesn't have to be. Just the first time a new GUID was seen.
* Accurate enemy sightings: The first time an enemy generated an Advanced Combat Log (melee hit, cast a spell etc.) which reveals its exact location at that time. I also consider melee hits from players and their pets to be accurate locations for this list since that'll usually be <10 yards away - good enough.
* A list of enemies that were summoned. Any enemy in this list will get ignored.
* A list of enemies that were killed. Any enemy in this list will get ignored.

### When is an enemy considered "new"
Source code available at `Service/CombatLog/Filters/CombatFilter.php::hasGenericDataNewEnemy()`. If the combat log's generic data (data found in all combat log events, see https://wowpedia.fandom.com/wiki/COMBAT_LOG_EVENT) `sourceGuid` or `destGuid` is:

* A creature (`Creature-`, `Pet-`, `GameObject-` or `Vehicle-`, especially the last is important as some bosses are considered vehicles), see https://wowpedia.fandom.com/wiki/GUID#Creature
* Its ID is part of the list of valid NPC IDs
* It's not killed yet
* There is no accurate sighting yet

### What is an accurate enemy sighting
Source code available at `Service/CombatLog/Filters/CombatFilter.php::isEnemyCombatLogEntry()`. An accurate sighting is when we're sure that this enemy was (very close to) a certain location at a certain point in time. Any Advanced Combat Log that the enemy produces would qualify as that reveals their position. But I consider melee hits from players and their pets to count as well. If an event matches the following:

* It's an advanced combat log (and not a special event such as UNIT_DIED or ENVIRONMENTAL_DAMAGE or something)
* Its suffix is of type "_DAMAGE" or "_CAST_SUCCESS" (see https://wowpedia.fandom.com/wiki/COMBAT_LOG_EVENT)
* If the source is NOT the enemy itself, disqualify all spells and their periodic damage. They reveal the location of the caster, not the enemy.
* Ignore all events that are enemy-on-enemy or enemy-on-self. Certain enemies are attacking one another or buffing themselves/one another _while the players are not engaged with them_. If you include them you'll drag in enemies that players never actually engaged.

## Determining if an enemy has died/is defeated
As soon as `UNIT_DIED` or `UNIT_DESTROYED` event is fired or if an enemy is defeated (by reaching a certain health %age). When such an event is fired, check the following:

* If the enemy was never first sighted
* If the enemy was already killed
* If the enemy was summoned
* If the enemy was not of a valid ID

If any of the above is true, the event shall be discarded. If it passes these checks however, the enemy is considered killed. At that point we keep the event which is most relevant to the start position of the enemy and the death of the enemy. 

### Get the event that is most relevant to the start position of an enemy
Source code available at `Service/CombatLog/Filters/CombatFilter.php::getEnemyEngagedEvent()`. Consider this scenario. An enemy is pulled by a ranged attack by the tank, and the tank sprints further to the next pack 50 yards down the line and all enemies are eventually killed there. The peculiar thing here is that we won't start receiving accurate enemy sightings (see above) until this enemy hits someone, casts something or until it's hit in the face with a sword/hammer. If we purely go by these accurate readings, we quickly find out that this accurate reading may not be that accurate at all, it's actually 50 yards away from where the enemy was at.

This is why we keep first sighting events. We keep them so that if an enemy is pulled away from its origin we still have an event where we KNOW it was within 40 yards of (~max range of a spell cast). Upon death of an enemy we will check if the accurate event is not further away than 40 yards away from the first sighting event. If it is, use the first sighted event. Otherwise, use the more accurate event.

This also has the benefit of the first sighting event coming from a safe location. The player would be out of combat, with potentially a trail of dead enemies behind them. So we know those can't be the correct NPC since well, they're dead. If you're tanking enemies further up the road right next to some more enemies, confusion is much more likely to happen and I can end up marking the wrong enemy as killed.

In the linked source code you can also find a list of NPC IDs and at what health %-age I consider them defeated (`DEFEATED_PERCENTAGE`).

# Finishing up
When you receive a `CHALLENGE_MODE_END` event all parsing stops and you can return the list of captured events.