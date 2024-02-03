Assuming you managed to [generate your own bundle](https://github.com/Raytwo/Cobalt/wiki/Custom-model-bundles) with Unity, some steps need to be taken to make it compatible with Fire Emblem Engage.

I won't be holding your hand much here, as it mostly relies on your knowledge of bundle editing and so, only the necessary steps to take will be documented.

You'll need:
* [Bundle tools v0.2.4 (Windows)](https://github.com/DivineDragonFanClub/divine-builder/blob/f0fba21d5a7ea3e7f99761fa4221109ee015c862/bundle_tools.exe)
* [Bundle tools v0.2.3 (Apple Silicon)](https://cdn.discordapp.com/attachments/1065367882290176060/1151567863157620816/bundle_tools)

## Fixing dependencies
Run the tool using your terminal of choice (cmd.exe for example) and pass the ``fix`` command, followed by the directory where you'd like to output the fixed files.

Example:
``bundle_tools.exe fix (your directory here)``

Make sure there are no space in the directory! Underscores (_) work as a replacement.

After loading for a tiny bit, you will be prompted for a ``settings.json`` file. Pick the one from your Unity project, which should be located in ``(path of your Unity project)/Library/com.unity.addressables/aa/(Your OS Target)``

<img width="311" alt="image showing settings.json" src="https://github.com/Raytwo/Cobalt/assets/3914917/acc77c57-ece8-4d32-9b9c-13ae4579976e">

It will say that the Shader file was skipped. That is supposed to happen, so don't worry, you did everything correctly.

Provided you did everything right, your patched files will be located in the output directory of your choice, ready to be loaded by the game. 

**(WARNING for older Cobalt version users)**: Your generated files must be replaced using the [file replacement](https://github.com/Raytwo/Cobalt/wiki/Mods#file-replacement) system from Cobalt. You cannot put your files in the Atmosphere romfs for this. TOML files are not needed anymore, so make sure to update Cobalt beforehand.

## Experimental one-click build
See [here](https://github.com/Raytwo/Cobalt/wiki/(Experimental)-One%E2%80%90click-Build-Addressables-and-run-bundle-tool) if you are willing to test an experimental one-click build flow that merges the steps of building addressables and running `bundle_tools`
