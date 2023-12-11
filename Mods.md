Early support for standalone mods has been implemented in Cobalt.

## File replacement
You can reproduce the hierarchy of the romfs (``/Data/StreamingAssets/...``) inside of your mod folder to replace files in the game while keeping them separate from other mods.

> [!NOTE]  
> There is currently no form of conflict management, so if multiple mods replace the same file, the last one being loaded will prevail.

## Merging
XML files from the ``fe_assets_gamedata`` directory can be merged for you at runtime provided you place them in the right directory.  
Patches go in ``./patches/xml/`` relative to your mod's root directory, should be unbundled, and have an ``.xml`` extension.

Check the [gamedata merging](https://github.com/Raytwo/Cobalt/wiki/Gamedata-merging) page for more details.

MSBT files can also be merged. Check the [MSBT merging](https://github.com/Raytwo/Cobalt/wiki/MSBT-Merging) page.