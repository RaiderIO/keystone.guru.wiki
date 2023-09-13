# Accessing game .blp files
In order to generate the map tiles you need to extract the .blp files from the game client. For this I use [CascExplorer](https://github.com/WoW-Tools/CASCExplorer). Download the latest release (it is in fact in pre-release for a long time and maintained). Fire it up, open storage as follows (change path where applicable):

![image](https://github.com/Wotuu/keystone.guru/assets/811809/76d4e605-37bf-4482-8580-c45984ecf3fb)

It will start loading the game assets in memory. You can also open an online storage but it'll take some time for it to download everything. Browse to the following location: `interface/worldmap`. Here you will find a giant list of all in-game locations and their map tiles. The names don't always match up with what the dungeon will be called in-game which is very annoying. In `app/Models/Dungeon.php` I tried to list the name in these files next to the dungeon name, for example:

`const DUNGEON_HALLS_OF_STONE            = 'hallsofstone'; // ulduar77`

> [!NOTE]
> Especially for older dungeons I found a trick to extract the correct dungeon name. Look up the dungeon on https://wowpedia.fandom.com/. That site will also have screenshots for the dungeon, including the dungeon map. If you open the screenshot you'll be able to see the file name. For example: https://wowpedia.fandom.com/wiki/Halls_of_Stone?so=search&file=WorldMap-Ulduar77.jpg. Ulduar77 meaning it'll be for Halls of Stone. This way you're leveraging the legwork someone else already did for you and you won't have to guess.

This way if you want to regenerate the tiles you at least know the dungeon in the in-game files. When you've found the folder you want to extract, select it and its contents (all .blp files). Right click and hit `Extract...`. Save them where you want.

![image](https://github.com/Wotuu/keystone.guru/assets/811809/9423f915-4cfd-4861-ba89-f769361b655c)

# Running MapTileGenerator (Java)
The private repository can be found at https://github.com/Wotuu/keystone.guru.maptilegenerator. Clone it to your machine and open it up with Intellij Idea Community Edition.

The tool is very much not made with the intention of anyone else using it so bear with me. The tool will do the following:

* Take the .blp files you just extracted
* Stitch them together in a single map file
* Cut the resulting map file to get rid of additional pixels on the right/bottom
* .. manual step in upscaling the cut images
* Take the upscaled image and split it up into 5 different zoom levels
* Compress the resulting images to produce the final result


The only file you should need to touch is `src/wowmapstitch/WoWMapStitch.java`. Open it up to find instructions in the file. At the top are a bunch of constants that you're probably going to have to change for it to be able to find your tiles. You also need `pngquant` and `BLP2PNG` which are attached below.

[MapStitchTools.zip](https://github.com/Wotuu/keystone.guru/files/12596732/MapStitchTools.zip)

# Upscaling generated tiles
You can use various tools for this, but I use https://www.topazlabs.com/gigapixel-ai for this task. Navigate to your working directory (specified above) and search for `cut_*.png` to find all cut files.

![image](https://github.com/Wotuu/keystone.guru/assets/811809/8a7f0d67-a736-49f1-b2ee-55e83b430499)

Take these files and have Gigapixel AI upscale them. Have it place the upscaled file in the directory that it found the original file in.

# Running MapTileGenerator v2 (Electric Boogaloo)
Now, comment Step 1 code and uncomment Step 3 code and let it run. You may need to change the `ImageSplitter` constructor depending on your wishes and the suffix that your software added to the resulting files. It'll take a while to complete but in the end you will have a dir in your working dir called `output` which contains a `tiles_compressed` folder. These are the resulting tiles which Keystone.guru can use and render maps on.