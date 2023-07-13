This feature has been somewhat tested but could use more testing by people who actually edit the hub_somniel script.

To use it, add a `.lua` file with the name of your choice to the root folder of your mod.

Make sure to pick a unique name that has low risks of conflict with other mods, because the Lua system won't support two functions with the same name.

The script should only have functions it uses (no duplicating the original script, this is _not_ a file swap), with the function to be called having the same name as your file.

Example: I have `NewUnits.lua` in my mod, therefore the Lua function that will be called by Cobalt is function `NewUnits()`.

Note:
The function will be called after `"MapOpening"` from `hub_somniel`.
Multiple Lua files are allowed.
`Include` and `Log` and all that stuff are functional and can be used as normal