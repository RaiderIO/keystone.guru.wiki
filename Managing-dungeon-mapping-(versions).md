# What are mapping versions?
A mapping version is a snapshot of a mapping of a dungeon. This includes all enemies, their packs, their patrols, any icons placed on the map etc. But also included are things like enemy forces (of each enemy and required total in a dungeon) and timer information. The rule of thumb is: anything that can be changed during the course of a season is part of the mapping. That way IF something is changed, I can release a new mapping version and everyone's routes can be brought up-to-date, without potentially destructively and forcefully upgrading their mapping. If Blizzard reduced the enemy forces of an enemy and someone had a neat 400/400 enemy forces, they now only have perhaps 390/400. Their route would be broken. With a new mapping version I show users a message that there is a new mapping version available and they can upgrade their route at their leasure and correct the route when they upgrade.

# Creating a new mapping version
You can create new mapping versions in two ways. The first is from the [dungeon edit page](https://mapping.keystone.guru/admin/dungeon/algeth-ar-academy), the second is to extract a mapping version from MDT (covered in the next section). 

![image](https://github.com/Wotuu/keystone.guru/assets/811809/dad60117-91d1-43ae-be2c-1572d4f80f78)

Pressing this button will take the current latest mapping version and make a full copy and bump its version.

![image](https://github.com/Wotuu/keystone.guru/assets/811809/02a6f638-2c2f-401f-abc6-0286ab8fcea6)

From the Floor management section, you can now start editing your new mapping version. If you want to view older mapping versions you can select a different version from the dropdown. Mapping versions that have been merged already and can be in-use by players already are marked as readonly and may not be edited. If you want to make changes you have to create a new mapping version.

![image](https://github.com/Wotuu/keystone.guru/assets/811809/1609517b-3be2-4abc-8d68-6a82aeb8f67b)


# Importing a new mapping version from MDT
Keystone.guru has a fully copy of MDT added as a Composer package. I use MDT to load his mapping and plot it on the map. I can also use PHP Lua to call some functions in MDT such as `ValidateImportPreset` which allows me to double check if an MDT string is actually valid or not. See `MDTBaseService.php` and `MDTImportStringService.php`.

## Updating MDT in Keystone.guru
In order to create a mapping version from MDT, you first need to update MDT to the latest version. To do this, open `composer.json` in the root of the project. At the top you can find this block of code:

```
    {
      "type": "package",
      "package": {
        "name": "nnoggie/mythicdungeontools",
        "version": "4.0.4.20",
        "source": {
          "url": "https://github.com/Wotuu/MythicDungeonTools.git",
          "type": "git",
          "reference": "80a31100dfdccecc1fc53ba6f47af2b2606edba6"
        }
      }
    }
```

I switch between my own fork of MDT and the actual MDT release, depending on if I made a merge request and want to have the to-be-merged-changes on Keystone.guru already or not. You can always replace my fork with `https://github.com/Nnoggie/MythicDungeonTools.git` instead. Next, update the version number to the latest of MDT. You can find that in the MDT's releases section on Github. Finally, you need to change the reference. This is the commit hash that you want to have checked out. You can find that from the commit list of MDT and copy the top commit's hash.

Finally, you need to scroll down a bit and find the entry for MDT and bump the version to equal what you entered above:
```
    "nnoggie/mythicdungeontools": "4.0.4.20",
```

You've now done all the configuration updates to update MDT. Finally, you need to run `composer update nnoggie/mythicdungeontools` in the root of your project (while SSHed into the `keystone.guru-app` container when working locally). This will actually download the latest MDT version from Github.

## Creating a new mapping version from MDT's mapping
Now that you have updated MDT to the latest version, we can import its mapping into a new mapping version. To do this, I have written some Laravel Artisan commands.

![image](https://github.com/Wotuu/keystone.guru/assets/811809/be4b5fe4-35b1-451c-b2f8-749fc90f1310)

An example of the command would be: `php artisan mdt:importmapping skywall force=true`. You can see the following output:

![image](https://github.com/Wotuu/keystone.guru/assets/811809/8bf527b6-5e4a-4f8d-85d8-306be1ca42b8)

I calculate a hash of the existing mapping and save that along with any imported MDT mappings so that I don't import the same version twice. See `\App\Service\MDT\MDTMappingImportService::getMDTMappingHash()`. If a change WAS detected it will import the mapping version. 

![image](https://github.com/Wotuu/keystone.guru/assets/811809/820fd602-270e-4b4a-bd17-0b924c959b80)

You can also enter an ID for a season to quickly re-import all mappings from that specific season: `php artisan mdt:importmapping 11 force=true`.

> [!NOTE]
> You can execute these commands locally to test, but if you actually want to update the mapping please run these commands in `/var/www/html/keystone.guru.mapping