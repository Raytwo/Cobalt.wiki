# Is this mod Cobalt compatible?/Why isn't this mod working with the other?
Cobalt compatible mods have game data files and message files unbundled in `[Mod Name]/patches/xml/` and `[Mod Name]/patches/msbt/`. This means the mod has a `Person.xml` instead of a `person.xml.bundle` or `accessories.msbt`instead of `accessories.msbt.bundle`. 

However, not all game files in a Cobalt compatible mod are unbundled. If the mod edits game scripts or dispos files, they will be left bundled as `*.txt.bundle` in `fe_assets_scripts` and `*.xml.bundle` in `fe_assets_gamedata/dispos` respectively. 

If game files are contained in a `romfs` folder, then the **mod is not Cobalt compatible**, since the game files are **bundled**. 
