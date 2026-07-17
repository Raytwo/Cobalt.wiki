When users have multiple mods installed, it's inevitable that some mods may end up changing the same files. Usually, this would require you to have to make compatibility packs with other mods. However, if you follow the steps in this guide, Cobalt can automatically merge your mods for you!

> [!NOTE]
> Cobalt loads mods  by alphanumeric order, meaning 0 - Axxxx is loaded first then 0 - Bxxxx.
>
>If a mod contains a [config.yaml,](https://github.com/Raytwo/Cobalt/wiki/Mods#configuration-file) it will have information on which required mods are needed for it to work. It will load whatever is listed on the dependencies first then the mod itself.
>
>In Cobalt v1.30.1  & the many versions before it, if there are multiple mods that edit the same line in the same XML file, even if they edit different values, only one will apply. This is planned on being changed in the future.
>
>You can use [Winmerge](https://winmerge.org/?lang=en) to put these edits into one file in the meantime.
 
### Setting up the files
Cobalt reads the same XML files that are contained in the game's bundle files. This should make for easy porting to this system - all you need to do is to extract the XML file from the bundle. 

The extracted XML files should then be placed in the `patches` directory in the root of your mod folder, for example, ``sd:/engage/mods/my amazing mod/patches``.

> [!WARNING]
> Note the capitalization here.

![Screenshot of the patches directory in a mod](https://github.com/Raytwo/Cobalt/assets/3914917/053781df-1dd9-453b-9f94-00d5f3e2c70a)

Then, when the game is booted up, Cobalt will automatically merge the different XML files across the various mods in the `mods` directory.

### Automated migration to Cobalt (experimental)
If your mod is set up as a romfs-only mod, you can try migrating it automatically with [this](https://github.com/DivineDragonFanClub/cobalt-migrator) tool.

### Debugging and Issues
If you wish to see or debug how the patches are being merged, create a directory called ``engage_patches`` at the root of you SD before booting the game. After booting it, check the directory to see how the patches were merged.

``Note 1``: This feature is can still run into a few issues due to the nature of automatic merging and what Engage expects.  
Keep that in mind and open an [issue](https://github.com/Raytwo/Cobalt/issues/new/choose) with a **complete** mod to reproduce the problem.

``Note 2``: If you have a XML bundle in your `romfs` or in any of the mods you use, this will be used as the file to apply the patches on.  
Make sure to delete your XML bundles when publishing mods if you update to this system.

###### Credits
<details>

Thank you triabolical for the note! Click [revisions](https://github.com/Raytwo/Cobalt/wiki/Gamedata-merging/_history) to see who else contributed to this page.
</details>