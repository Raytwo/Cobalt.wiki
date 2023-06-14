## NOT ALL FILES ARE SUPPORTED YET, please refer to the list below

XML files from the ``gamedata`` directory can be automatically merged at runtime provided they are in the correct directory.

Patch files (aside from AssetTable) are nothing more than a decompressed XML from the bundle with your modifications applied to them.
This should make for easy porting to this system.  

**However, more steps are needed for AssetTable, [see below](https://github.com/Raytwo/Cobalt/wiki/Gamedata-merging#assettable).**

![Screenshot of the patches directory in a mod](https://cdn.discordapp.com/attachments/516416628150239245/1116382538672373880/image.png)

``Note 1``: This feature is in need of extensive testing and will most likely have a few bugs here and there.  
Keep that in mind and open an [issue](https://github.com/Raytwo/Cobalt/issues) with a **complete** mod to reproduce the problem.

``Note 2``: If you have a XML bundle in your romfs or in any of the mods you use, this will be used as the file to apply the patches on.  
Make sure to delete your XML bundles when publishing mods if you update to this system.

## List
Here is a list of the currently supported gamedata files and sheets

* Person
* Skill
* Shop
* Item
> Item, Forge and Accessory sheets only
* God
* Job
* AnimSet
* Params
* Chapter

## AssetTable
Due to the way the AssetTable is set up, automatic merging can not be performed.

There are certain rules that apply:
* Unlike the other files, a patch AssetTable **can** be stripped to only contain the modded entries.
* Any entry that does not have text in the ``Comment`` attribute will be ignored.
* In case the comment cannot be treated as a [command](https://github.com/Raytwo/Cobalt/wiki/Gamedata-merging#commands), the entry will be ignored.
* Modded entries are processed in reverse order.

### Commands
Only the following commands and their argument(s) are accepted:
* ``!Append``
> Adds this entry at the end of the AssetTable
* ``!Modify X``
> Replaces the entry at index X with this one. Not the line in the file, the INDEX of the Entry. Starting at 0.
* ``!Insert X``
> Insert the entry at index X, pushing every other entry behind it. Not the line in the file, the INDEX of the Entry. Starting at 0.

However, do note that it is not impossible that more commands are added down the road.