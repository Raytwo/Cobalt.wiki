XML files from the ``gamedata`` directory can be automatically merged at runtime provided they are in the correct directory.

Patch files are nothing more than a decompressed XML from the bundle with your modifications applied to them. _(Basically just the same xml files you find in the bundles but outside of it, if that wasn't clear)_
This should make for easy porting to this system.  

![Screenshot of the patches directory in a mod](https://github.com/Raytwo/Cobalt/assets/3914917/053781df-1dd9-453b-9f94-00d5f3e2c70a)

If you wish to see/debug how the patches are applies, create a directory called ``engage_patches`` at the root of you SD before booting the game.

``Note 1``: This feature is in need of extensive testing and will most likely have a few bugs here and there.  
Keep that in mind and open an [issue](https://github.com/Raytwo/Cobalt/issues) with a **complete** mod to reproduce the problem.

``Note 2``: If you have a XML bundle in your `romfs` or in any of the mods you use, this will be used as the file to apply the patches on.  
Make sure to delete your XML bundles when publishing mods if you update to this system.

## List
Here is a list of the currently supported gamedata files and sheets

* Person
* Skill
* Shop
* Item
> Item, Forge, Enhance, Exchange rate, Interaction, Engrave, Rewards and Accessory sheets only
* God
* Job
* AnimSet
* Params
* Chapter
* AssetTable
* Animal
* Calculator