When users have multiple mods installed, it's inevitable that some mods may end up changing the same files. Usually, this would require you to have to make compatibility packs with other mods. However, if you follow the steps in this guide, Cobalt can automatically merge your mods for you!

### Setting up the files
Cobalt reads the same XML files that are contained in the game's bundle files. This should make for easy porting to this system - all you need to do is to extract the XML file from the bundle. 

The extracted XML files should then be placed in the `patches` directory in the root of your mod folder, for example, ``sd:/engage/mods/my amazing mod/patches``. Note the capitalization here - they must have the exact same capitalization as listed [here](https://github.com/Raytwo/Cobalt/wiki/Gamedata-merging#supported-gamedata-files).

![Screenshot of the patches directory in a mod](https://github.com/Raytwo/Cobalt/assets/3914917/053781df-1dd9-453b-9f94-00d5f3e2c70a)

Then, when the game is booted up, Cobalt will automatically merge the different XML files across the various mods in the `mods` directory.

### Patch formatting guidelines
- Make sure the xml attributes stay in the same order as they do in the original everywhere.
- Each XML-Tag must be on one line and one must not span across multiple lines

Examples:  
```xml
<!-- original -->
<Param Bid="AAAA" Condition="BBB" /> 
<!-- Example 1 -->
<Param Condition="BBB" Bid="AAAA" /> <!-- this patch will merge incorrectly -->
<!-- Example 2 -->
<Param Bid="AAAA"
     Condition=“BBB” /> <!-- this will crash cobalt -->
```

### Automated migration to Cobalt (experimental)
If your mod is set up as a romfs-only mod, you can try migrating it automatically with [this](https://github.com/DivineDragonFanClub/cobalt-migrator) tool.

### Debugging and Issues
If you wish to see or debug how the patches are being merged, create a directory called ``engage_patches`` at the root of you SD before booting the game. After booting it, check the directory to see how the patches were merged.

``Note 1``: This feature is can still run into a few issues due to the nature of automatic merging and what Engage expects.  
Keep that in mind and open an [issue](https://github.com/Raytwo/Cobalt/issues/new/choose) with a **complete** mod to reproduce the problem.

``Note 2``: If you have a XML bundle in your `romfs` or in any of the mods you use, this will be used as the file to apply the patches on.  
Make sure to delete your XML bundles when publishing mods if you update to this system.