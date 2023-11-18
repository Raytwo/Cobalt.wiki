Very early support for plugins has been implemented into Cobalt.

## What is a "plugin"?

Also known as "code modding", it is an advanced way of modifying the game's logic by writing code in the form of plugins (think ``DLL`` files on Windows) to be loaded by Cobalt.

As an example, Cobalt itself can be seen as a more advanced form of plugin, known as a "mod loader". It is the plugin that loads other plugins and help them interact with each other.

## How do I make one?
> [!IMPORTANT]
> While efforts have been made to make it accessible to beginners, please keep in mind that this is an advanced topic.  
> You will be required to know or learn some programming, specifically the [Rust](https://www.rust-lang.org/) language.

Since the topic is fairly complex and requires some guidance, a [separate repository](https://github.com/DivineDragonFanClub/plugin_hub) exists to provide setup, learning and usage instructions.

> [!NOTE]
> Please keep in mind that everything provided was initially made for Cobalt exclusively.  
> This means you might run into small quirks when trying to use the [Unity](https://github.com/DivineDragonFanClub/unity) or [Engage](https://github.com/DivineDragonFanClub/engage) libraries.
>
> If you run into an issue, consider opening an issue or a Pull request on the relevant repository.

## How should I distribute them?
Plugins are to be distributed in a regular Cobalt mod by placing the ``.nro`` file at the root of the mod's directory.

There are certain conditions tied to the use of our work:

### Public plugins
Due to the rapidly changing nature of code modding and the fact that incompatibilities can and WILL arise, you are asked to provide a link to a **PUBLIC** Github repository alongside your mod and therefore make it open-source.

This link is to be distributed visibly either in the mod's description and/or in a README file in the downloadable archive (or as a separate file if you choose to only upload the ``.nro`` file).

Assuming you take from another public codebase, remember to give credits to the original author if needed.

> [!WARNING]
> [Licenses](https://choosealicense.com/) used by the codebase you're taking from must be respected if present.

We reserve the right to ask for the takedown of a plugin if it is discovered that they do not abide by these rules after being asked to comply.

The reasons for these rules are as follow:
* Having a way to maintain your plugin in your stead should you move on from Engage modding.
* Fix compatibility issues with recent Cobalt/library changes if needed and you cannot/will not do it yourself.
* Make the community a place for sharing and learning, we do not appreciate hoarding and withholding information for brownie points.
* If your plugin takes over a key function in Engage to achieve something that multiple people might want to also use, the code can be improved to make it possible.

### Private plugins
We are aware that some people might prefer to not distribute their code because they commissioned a plugin for their own use, consider their code "too bad to be seen" or potential other reasons.

> [!IMPORTANT]
> Considering every Engage plugin will make use of Cobalt code in some way, you are granted permission to use the ``Unity``, ``Engage`` and ``CobAPI`` crates without our explicit consent.  
> Please be aware that we might still ask to see the code privately if we witness your plugin and consider some features to be useful for the community.

For any such case, the rules are as follow:
* You are allowed to keep your code private as long as the plugin is not publicly distributed, in which case you'll have to abide by the rules for public plugins.
* It is also acceptable to not distribute code for a future update publicly until that update is released.
* Assuming you reused someone else's **public** code in your **private** plugin, please ask for their consent beforehand and provide a private access to the code if asked by the original author.

> [!WARNING]
> [Licenses](https://choosealicense.com/) used by the codebase you're taking from must be respected if present.  
> If the license is incompatible with closed-source or commercial use, you are not to take from the author without their explicit consent.

**Last changes to these conditions: 11/18/2023**