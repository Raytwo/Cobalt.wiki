> [!NOTE]
> Info in any Lythos or [Cobalt Wiki](https://github.com/Raytwo/Cobalt/wiki) page may be unnecessary, disorganized, outdated, inaccurate, missing, etc, so we highly encourage you to edit pages to improve them!
> 
> Assume everything is straight from the game unless stated otherwise & if there are any restrictions, you can [code mod](https://github.com/Raytwo/Cobalt/wiki/Plugin-loading) your way out of them. 
>
> Please use [Astra.](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Astra)
>
> There is some text you may not be able to edit with Astra. If you find you can't edit some text & someone hasn't made an issue already, please make one [here.](https://github.com/thane98/Astra/issues)
>
> While testing your Astra/TXT edits & your game is running, please use the [Cobalt reload messages feature,](https://github.com/Raytwo/Cobalt/wiki/Game-data-&-message-reload) or the [Divine Dragon Debugger!](https://discord.com/channels/1081322520516493384/1512923936114081893) Both are huge time saves, but the latter is an even bigger time save!
> 
> <u>**While you can edit text with the debugger, it can't create mod files or save the edits you made with it within your mod files!**</u>

Cobalt uses the plain text MSBT format defined by [astra-msbt](https://github.com/thane98/astra-msbt).
> [!NOTE]
> If you have a Cobalt mod currently using `.msbt` files, you can use [this](https://github.com/DivineDragonFanClub/cobalt-migrator/releases/tag/0.0.6) experimental tool to help with the migration to `.txt`.

## How to
Most of the time, you should be using [Astra.](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Astra) If Astra can't edit/or add the text you're looking for, use the [Divine Dragon Debugger](https://discord.com/channels/1081322520516493384/1512923936114081893) to find it & the right file of where the text should be placed. Make sure you unview your text & view it again to see the effects apply in real time.

Use [astra-msbt](https://github.com/thane98/astra-msbt) to dump MSBT bundles into plain text for editing. You can also make your own `.txt` files as long as they follow the proper format, which is depicted in the example below.

> [!WARNING]
> If any of your message labels, `[MXID_Thing]`, contain any non Alphabet or non plain alphanumeric Alphabet characters (except underscores, `_`), Cobalt will panic! It'll likely stay this way for a long time. If the [linked issue](https://github.com/thane98/Astra/issues/41) is fixed, maybe this too will also be changed soon after.

```ini
[MAID_QueenNia]
Lifesage Attire

[MAID_H_QueenNia]
The casual outfit of Queen Nia, a healer hailing from Aionios.
Her command of water can fell foes and heal allies in the same beat.
```
The above will add 2 new labels to the file it is patching.

Place your **unbundled** `.txt` file(s) in `/patches/msbt/`, and follow the same hierarchy as the game's `fe_asset_message` directory (`patches/msbt/message/us/usen/accessories.txt`, for example).

If you wish to use a ``.txt`` file globally for any language you did not provide a localization for, place it in ``patches/msbt/message`` instead (`patches/msbt/message/accessories.txt`, for example).  
Patches in the language folders will prevail for their respective language if available.

> [!WARNING]
> Your filenames must be **LOWERCASE**.

If you use `astra-msbt` to dump an MSBT for editing, you should only keep the entries that you have changed. If you include unchanged entries, you may conflict with other mods that actually do edit those entries.