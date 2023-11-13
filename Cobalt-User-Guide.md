### What is Cobalt?

### How do install Cobalt?
See the instructions [here](https://github.com/Raytwo/Cobalt)

### How can I double check if I've installed Cobalt correctly?
When the game reaches the title screen, check the lower right hand corner. It should say Cobalt and the version number. If you don't see this, it means Cobalt was not installed properly. 

### How do I install Cobalt mods?
There are two ways to install a Cobalt mod.

1. After downloading the mod, extract the folder in the zip file and place it in `engage/mods`.
2. If the zip is formatted for Cobalt, it can just be put in `engage/mods`.

> [!WARNING]
> The [Skill XML Limit Expansion](https://gamebanana.com/mods/442774) patch and the [58 Unit Expansion Code Patch](https://gamebanana.com/mods/437790) are not Cobalt mods. 
> Refer to their own instructions for installation.

### Actually, what does it mean for a mod to be a Cobalt mod?
Usually, the mod author will include a note if a mod is meant for Cobalt.

A Cobalt mod is a folder which can contain a `Data` folder and/or a `patches` folder. Cobalt will then read from these folders to load the mod.

### The mod I want to use doesn't say it's for Cobalt - is there anything I can do?
If the mod is for Fire Emblem Engage 2.0.0, and the mod folder contains a `romfs` folder, you may be able to convert it into a Cobalt mod with [this](https://github.com/DivineDragonFanClub/cobalt-migrator) tool.

> [!WARNING]
> Code mods, sometimes known as `exefs` mods, cannot be converted into Cobalt mods as Cobalt doesn't know what to do with them. 

### How many mods can I install?
You can install as many as you want. Cobalt will do its best to merge all the mods for you automatically. 

### How do I disable a Cobalt mod?
If you put a period `.` at the start the name of the mod's folder or zip, Cobalt will not load that mod.

### The game is crashing when I add a new mod, what should I do?
First, try removing the latest mods that you installed. If you installed many, try removing them all and adding them back one-by-one until the game no longer crashes.

If this doesn't work, try reaching out to the mod author.

### The game is crashing after I updated Cobalt
It's possible that a new Cobalt feature is causing some instability with your set of mods. Check the mod's webpage and see if the author is aware of any issues.

You can downgrade your Cobalt version to your previous version to continue playing until the issue is fixed. 


