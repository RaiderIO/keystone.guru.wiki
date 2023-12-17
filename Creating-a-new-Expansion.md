# Creating a new Expansion
Whenever a new expansion is announced, it needs to be added to Keystone.guru. There's a few things that need happening for this in order to make everything work. It's not a lot, let's get right to it.

## Adding a new Expansion in the seeder
The [seeders](https://github.com/Wotuu/keystone.guru/wiki/Seeders) contain all the static data for Keystone.guru. This is the data that does not change during the runtime of the site - things that users cannot edit. They will only change whenever the site is updated and as such can be cached heavily. Expansions are one of these things. 

In folder `database/seeders/ExpansionsSeeder.php` exists a list of Expansions that currently exist in the platform. Simply add your new expansion here just like the other expansions are added. You will need to add your [translation key](https://github.com/Wotuu/keystone.guru/wiki/Managing-localization) for this expansion in the file `resources/lang/en-US/expansions.php`.

There are admin pages available to edit expansions, but they are not being used. It was literally one of the first things I ever built for the site, managing it through Seeders is a better way.

## Adding the expansion icon
Create a new file in `resources/assets/images/expansions/<shortname>.png`. I download the icons from https://wowpedia.fandom.com/wiki/Expansion. If none exists, wait for one to appear. I'm not a graphical guy so I can't create the icons myself.

## Adding the Expansion constants
Open up `app/Models/Expansion.php`. Scroll down a bit, you'll see `const EXPANSION_DRAGONFLIGHT = 'dragonflight';` at some point (line 59 at the time of writing this). Add a new constant for your new expansion. Also add this constant to `const ALL = [..]`. 

## Adding the new expansion to the MDT importer/exporter
Assuming MDT has added the new expansion to its files, open the file `app/Logic/MDT/Conversion.php`. This file contains all kinds of conversions and constants related to mapping KSG <-> MDT. 

Fill in `const EXPANSION_NAME_MAPPING = [..]` and `const DUNGEON_NAME_MAPPING = [..]` as appropriate.

## Adding graphics (optional)
You can customize the background that you see when you visit for example https://keystone.guru/routes/shadowlands. To do this, in `resources/assets/dungeons/<expansion>` simply add a file called `wallpaper.jpg` and it will be used as a background. I recommend a 1080p .jpg image, but you can make it smaller if you're concerned about bandwidth. Idk I just like to have things high enough resolution. I hate being able to count pixels 😄 .

You're now done with adding the new expansion. Don't forget to [add new seasons](https://github.com/Wotuu/keystone.guru/wiki/Creating-a-new-Season) for this expansion!