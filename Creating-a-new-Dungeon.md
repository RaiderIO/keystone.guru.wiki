# Creating a new Dungeon
Blizzard likes to add new dungeons, thankfully. Keeps the game fresh. Keystone.guru will need to be updated to support this dungeon. This is a multi-step process that is quite involved. Most things are manual work, but at least for some things I wrote tools to help you. A summary as as follows

* [Create map tiles](https://github.com/Wotuu/keystone.guru/wiki/Creating-map-tiles-for-a-new-dungeon)
* Add dungeon to Dungeon.php
* Adjust Conversion.php for MDT support
* [Add localization text to resources/lang/{locale}/dungeons.php](https://github.com/Wotuu/keystone.guru/wiki/Managing-localization)
* Add dungeon to https://mapping.keystone.guru/ (be sure to read https://github.com/Wotuu/keystone.guru/wiki/Managing-dungeon-mapping)
* Import NPCs
* [Create a new mapping version and populate it with enemies etc.](https://github.com/Wotuu/keystone.guru/wiki/Managing-dungeon-mapping-(versions))
* Create various dungeon graphics

# Add dungeon to Dungeon.php
Dungeon.php contains a list of constants, one for each dungeon. Add one there:

```
const DUNGEON_DAWN_OF_THE_INFINITE_GALAKRONDS_FALL = 'dawn_of_the_infinite_galakronds_fall';
```

Then, add that constant in the `const ALL = [...]` constant as well. See [constant structure](https://github.com/Wotuu/keystone.guru/wiki/Project-structure#constant-structure) for more information.

> [!NOTE]  
> When you add a raid, add the constant to `const ALL_RAID = [...]` instead.

# Adjust Conversion.php for MDT support
`Conversion.php` is a helper class for handling all kinds of conversions for Keystone.guru <-> MDT. This is to prevent these conversions from being spread out across the codebase, making it harder to maintain. In this file, you also have to add the new dungeon constant to the appropriate array, and assign it the file name that MDT has assigned it. If MDT has not added the dungeon yet you can leave it empty or make one up on your own, but the MDT importer/exporter will not work until things match up exactly!

# Add dungeon to https://mapping.keystone.guru/
This is only possible after you've added the constant to the `development` branch and pushed it. The mapping environment will update automatically (as described in [managing dungeon mapping](https://github.com/Wotuu/keystone.guru/wiki/Managing-dungeon-mapping)), and you will be able to simply go to https://mapping.keystone.guru/admin/dungeons, hit `Create dungeon` in the top right and fill in the form.

# Create Floors
Once you have added your dungeon, you need to fill it with floors. You can do two things. Either you can fill in the form for adding a new floor manually, or you can fill in the translation file for the dungeon properly, and run the following command:

```
php artisan dungeon:createmissingfloors
```

This command will scan the translation files for dungeons that don't have floors yet in the database, and if it found missing floors, it will insert them for you in the database. It saves a bit of double work, but it's not the end of the world if you do it manually.

Please ensure that the floors are listed in the SAME order as they are in-game to reduce confusion by players when they try to switch floors.

# Create Floor Connections
Once all your floors are created, you must assign their connections to other floors. Floor connections describe that yes, you can move from floor A to floor B in-game. But not from floor A to floor C for example. Assuming your dungeon has more than one floor, edit the first floor and scroll to the bottom, you will see a list of connected floors.

![image](https://github.com/Wotuu/keystone.guru/assets/811809/daa0a05d-f9aa-4451-8a8d-846cf59ded99)

Tick the checkbox on the left for which floor you want to enable a connection, and then select the direction of the arrow on the map for each floor switch marker. 

> [!NOTE]
> You can override the direction on each floor switch marker, the direction on the floor connection is merely a default.

# Import NPCs
The easiest way to do this is to use Wowhead. Go to https://www.wowhead.com/npcs and use the filter `Found in...` and select your dungeon. You may need to switch to the PTR version of Wowhead if you're adding dungeons not yet live. Hit `Apply filter`.

![image](https://github.com/Wotuu/keystone.guru/assets/811809/b5906e5e-d1f1-471b-b8ae-a671ca8367f1)

Then, view the page's source in the browser. You want to scroll all the way down in the source and look for the line that starts with `new Listview({"sort":["popularity"],"maxPopularity":398,"id":"npcs","template":"npc","data":[{"`. You want to copy the JSON (so not `new Listview(`). Then, go to https://mapping.keystone.guru/admin/tools/npcimport and paste your json. Hit `Submit` and you will then see a page listing what the site did for each added (or updated) NPC.

> [!WARNING]
> This will only work as long as Wowhead doesn't update their JSON structure. They haven't in a few years and I don't expect they will update it. But you never know. Also, the data may be incomplete. You'll still have to double check if all bosses are correctly marked as bosses for example. Especially rares tend to be misplaced, though that isn't a problem in Retail WoW.

Alternatively, you can open the NPC page for each individual NPC on Wowhead and simply create NPCs manually. I used to do this, it kinda sucks, hence me investing time to create the above. It's much quicker. https://mapping.keystone.guru/admin/npcs will allow you to create (and edit!) NPCs if you prefer this route.

# Create various dungeon graphics
The folder `resources/assets/images/dungeons` contains a list of graphics per dungeon (grouped by expansion). You need to create 3 images per dungeon, which are all based on either the loading screen or Blizzard's official image for the dungeon:

* <key>.jpg, 600x300
* <key>_3-2.jpg, 450x300 (this is used to for the route cards at https://keystone.guru/routes/dragonflight/season/3 for example)
* <key>_transparent.png, 600x300, 80% transparancy (I believe this was added so it helped with light/dark themes, or that the text would be easier readable. Not quite sure anymore but it's needed)