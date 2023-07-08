Early support for standalone mods has been implemented in Cobalt.

## Location
Mods go on the SD card in the ``sd:/engage/mods/`` directory. Each mod requires a directory with a unique name.  
Example: ``sd:/engage/mods/my amazing mod/``

## File addition
For the time being, TOML files used with [Catalog Bundle Tool](https://github.com/Raytwo/catalog_bundle_tool) can be put as-is at the root of your mod's directory.  
They will all be loaded and the user's Catalog.bundle will be edited on-the-fly.

Tip: If you are worried about a TOML depending on another TOML being loaded first, consider merging them.

## File replacement
You can reproduce the hierarchy of the romfs (``/Data/StreamingAssets/...``) inside of your mod folder to replace files in the game while keeping them separate from other mods.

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