Assuming you managed to generate your own bundle with Unity, some steps need to be taken to make it compatible with Fire Emblem Engage.
I won't be holding your hand much here, as it mostly relies on your knowledge of bundle editing and so, only the necessary steps to take will be documented.

You'll need:
* [Bundle tools v0.2.3 (Windows)](https://cdn.discordapp.com/attachments/785273624109645865/1146547807797383289/bundle_tools.exe)
* [Bundle tools v0.2.3 (Apple Silicon)](https://cdn.discordapp.com/attachments/1065367882290176060/1151567863157620816/bundle_tools)

## Fixing dependencies
Run the tool using your terminal of choice (cmd.exe for example) and pass the ``fix`` command, followed by the directory where you'd like to output the fixed files.

Example:
``bundle_tools.exe fix ./out/``

After loading for a tiny bit, you will be prompted for a ``settings.json`` file. Pick the one from your Unity project, which should be located in ``PROJECTNAME_Data/StreamingAssets/aa/``.

![image](https://cdn.discordapp.com/attachments/345670285040680982/1134864370489372802/image.png)

> [!NOTE]
> If you are getting an error here, it most likely means you used an old Unity project that was shared around.  
> Rename the ``Switch`` directory to ``StandaloneWindows64`` and try again.

Provided you did everything right, your patched files will be located in the output directory of your choice, ready to be loaded by the game.

**(WARNING for older Cobalt version users)**: Your generated files must be replaced using the [file replacement](https://github.com/Raytwo/Cobalt/wiki/Mods#file-replacement) system from Cobalt. You cannot put your files in the Atmosphere romfs for this. TOML files are not needed anymore, so make sure to update Cobalt beforehand.