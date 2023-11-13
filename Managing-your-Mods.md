Mods go on the SD card in the ``sd:/engage/mods/`` directory. Note that if you are using a emulator, you'll have to use their own ``sdcard`` directory for this purpose.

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