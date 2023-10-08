Cobalt uses the plain text MSBT format defined by [astra-msbt](https://github.com/thane98/astra-msbt).

## Breaking changes to this feature
Previously, this feature used `.msbt` binary files and not `.txt` (see [deprecation announcement](https://github.com/Raytwo/Cobalt/discussions/33)). If you have a Cobalt mod currently using `.msbt` files, you can use [this](https://github.com/DivineDragonFanClub/cobalt-migrator/releases/tag/0.0.6) experimental tool to help with the migration to `.txt`.

## How to
Use [astra-msbt](https://github.com/thane98/astra-msbt) to dump MSBT bundles into plain text for editing. You can also make your own `.txt` files as long as they follow the proper format, which is depicted in the example below.

```ini
[MAID_QueenNia]
Lifesage Attire

[MAID_H_QueenNia]
The casual outfit of Queen Nia, a healer hailing from Aionios.
Her command of water can fell foes and heal allies in the same beat.
```
The above will add 2 new labels to the file it is patching.

Place your **unbundled** `.txt` file(s) in `/patches/msbt/`, and follow the same hierarchy as the game's `fe_asset_message` directory (`patches/msbt/message/us/usen/accessories.txt`, for example).

If you use `astra-msbt` to dump an MSBT for editing, you should only keep the entries that you have changed. If you include unchanged entries, you may conflict with other mods that actually do edit those entries.

## Notes on file naming
![msbtmergingClarity](https://github.com/Raytwo/Cobalt/assets/98361228/e7afdfdc-56fa-4358-bff3-949d2059af2c)

The patch file names are case-sensitive and must be named the exact same way as the game's MSBT bundles are.

(`patches/msbt/message/us/usen/**item**.txt`) is the correct way  
(`patches/msbt/message/us/usen/**Item**.txt`) is incorrect
