# Accessing game .blp files
In order to generate the map tiles you need to extract the .blp files from the game client. For this I use [CascExplorer](https://github.com/WoW-Tools/CASCExplorer). Download the latest release (it is in fact in pre-release for a long time and maintained). Fire it up, open storage as follows (change path where applicable):

![image](https://github.com/Wotuu/keystone.guru/assets/811809/76d4e605-37bf-4482-8580-c45984ecf3fb)

It will start loading the game assets in memory. You can also open an online storage but it'll take some time for it to download everything. Browse to the following location: `interface/worldmap`. Here you will find a giant list of all in-game locations and their map tiles. The names don't always match up with what the dungeon will be called in-game which is very annoying. In `app/Models/Dungeon.php` I tried to list the name in these files next to the dungeon name, for example:

`const DUNGEON_HALLS_OF_STONE            = 'hallsofstone'; // ulduar77`

> [!NOTE]
> Especially for older dungeons I found a trick to extract the correct dungeon name. Look up the dungeon on https://wowpedia.fandom.com/. That site will also have screenshots for the dungeon, including the dungeon map. If you open the screenshot you'll be able to see the file name. For example: https://wowpedia.fandom.com/wiki/Halls_of_Stone?so=search&file=WorldMap-Ulduar77.jpg. Ulduar77 meaning it'll be for Halls of Stone. This way you're leveraging the legwork someone else already did for you and you won't have to guess.

This way if you want to regenerate the tiles you at least know the dungeon in the in-game files. When you've found the folder you want to extract, select it and its contents (all .blp files). Right click and hit `Extract...`. Save them where you want.

![image](https://github.com/Wotuu/keystone.guru/assets/811809/9423f915-4cfd-4861-ba89-f769361b655c)


# Running MapTileGenerator

# Upscaling generated tiles

# Running MapTileGenerator v2 (Electric Boogaloo)