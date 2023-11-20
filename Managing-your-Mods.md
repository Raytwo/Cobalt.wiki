## Location
Mods go on the SD card in the ``sd:/engage/mods/`` directory. Note that if you are using a emulator, you'll have to use the emulator's own ``sdcard`` directory for this purpose.

Each mod requires either a directory or ``.zip`` file with a unique name.

> [!NOTE]  
> Directory mods must contain the ``/Data`` and/or ``/patches`` directories.

> [!WARNING]  
> Zipped mods must contain the root of the mod (the ``/Data`` and ``/patches`` directories) and will **NOT** load if they have a parent directory.

Example:  
![image](https://github.com/Raytwo/Cobalt/assets/18125485/ae206d60-8559-4577-b355-38b12e7eabbd)

Acceptable:
* ``sd:/engage/mods/My Amazing Mod/``
* ``sd:/engage/mods/MyMod.zip`` with a ``/Data`` and/or ``/patches`` directory at the root

Incorrect:
* ``sd:/engage/My Amazing Mod/``
* ``sd:/engage/mods/My Amazing Mod/My Amazing Mod/``
* ``sd:/engage/mods/MyMod.zip`` with a directory containing ``/Data`` and/or ``/patches`` directory at the root

## Toggling
Mods can be prevented from loading by adding a ``.``(period) at the start of their name.

For example, ``sd:/engage/mods/.My Amazing Mod/`` and ``sd:/engage/mods/.MyMod.zip`` will not be loaded by Cobalt.

> [!NOTE]  
> Managing your mods directly from the game is planned, but not a priority.

![Screenshot representing the inside of a mod directory](https://cdn.discordapp.com/attachments/1067839641203527700/1112121459377197128/image.png)
