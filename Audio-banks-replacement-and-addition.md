> [!CAUTION]
> This feature currently does NOT support zipped mods!

Cobalt allows you to replace Wwise ``.bnk`` and ``.wem`` files by simply placing them in the appropriate directory in your mod.

## Bank addition
Any ``.bnk`` file with a unique name (meaning one that doesn't already exist in the game) found within ``Data/Audio/GeneratedSoundBanks/Switch/`` or its subdirectories in a mod will be added as a bank to be loaded **permanently** before any other bank in the game (such as ``BGM.bnk``).

The following rules apply:
- Custom banks will **always** be loaded before the game's.
- Banks can have the same Events, but whatever bank is loaded first will prevail on the others.
- Events **cannot** be merged if there are duplicates. This means that anything involving adding voicelines to any character in the game will involve a LOT of work and duplicate files unless a code mode is made to work around it.
- Your bank is permanently loaded on boot, you **cannot** replace it while the game is running.

## Loading order
> [!NOTE]
> Bank and ``wem`` files are searched in the following order by the game

1. Patch/Patch#/Audio in order
    - Language directories
    - Common directory
2. GeneratedSoundBanks/Switch
    - Language directories
    - Common directory