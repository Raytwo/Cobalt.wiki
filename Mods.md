Early support for standalone mods has been implemented in Cobalt.

## Location
Mods go on the SD card in the ``sd:/engage/mods/`` directory. Each mod requires a directory with a unique name.  
Example: ``sd:/engage/mods/my amazing mod/``

## File replacement
You can reproduce the hierarchy of the romfs (``/Data/StreamingAssets/...``) inside of your mod folder to replace files in the game while keeping them separate from other mods.

Example: 

``sdcard/engage/mods/MarmotTamer/romfs/Data/StreamingAssets/...`` 

^Would attempt to replace anything in the game with anything inside.

``sdcard/engage/mods/MarmotTamer/Data/StreamingAssets/...`` 


^Would add anything inside to the catalog of the game to be used as a new asset.


Note: There is currently no form of conflict management, so if multiple mods replace the same file, the last one being loaded will prevail.

## Toggling
Mods can be prevented from loading by appending a ``.``(period) at the start of their name.  
Managing your mods directly from the game is eventually planned, but not a priority.

![Screenshot representing the inside of a mod directory](https://cdn.discordapp.com/attachments/1067839641203527700/1112121459377197128/image.png)

## Merging
(Some) XML files from the ``fe_assets_gamedata`` directory can be merged for you at runtime provided you place them in the right directory.  
Patches go in ``./patches/xml/`` (Prior to Cobalt v0.9.0, they used to be in ``./patches/``) relative to your mod's root directory, be unbundled and have a ``.xml`` extension.

If you need more explanations, check the [gamedata merging](https://github.com/Raytwo/Cobalt/wiki/Gamedata-merging) page!

MSBT files (used for user-facing strings) can also be merged. Check the [MSBT merging](https://github.com/Raytwo/Cobalt/wiki/MSBT-Merging) page!