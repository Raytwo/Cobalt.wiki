Assuming you managed to generate your own bundle with Unity, some steps need to be taken to make it compatible with Fire Emblem Engage.
I won't be holding your hand much here, as it mostly relies on your knowledge of bundle editing and so, only the necessary steps to take will be documented.

# New method
Please note that this method is still in development and might not be perfect yet.

You'll need:
* [Bundle tools v0.2.3 (Windows)](https://cdn.discordapp.com/attachments/785273624109645865/1146547807797383289/bundle_tools.exe)
* [Bundle tools v0.2.3 (Apple Silicon)](https://cdn.discordapp.com/attachments/1065367882290176060/1151567863157620816/bundle_tools)

## Fixing dependencies
Run the tool using your terminal of choice (cmd.exe for example) and pass the ``fix`` command, followed by the directory where you'd like to output the fixed files.

Example:
``bundle_tools.exe fix ./out/``

After loading for a tiny bit, you will be prompted for a ``settings.json`` file. Pick the one from your Unity project, which should be located in ``PROJECTNAME_Data/StreamingAssets/aa/``.

![image](https://cdn.discordapp.com/attachments/345670285040680982/1134864370489372802/image.png)

Note: If you are getting an error here, it most likely means you used an old Unity project that was shared around. Rename the ``Switch`` directory to ``StandaloneWindows64`` and try again.

Provided you did everything right, your patched files will be located in the output directory of your choice, ready to be loaded by the game.

**(WARNING for older Cobalt version users)**: Your generated files must be replaced using the [file replacement](https://github.com/Raytwo/Cobalt/wiki/Mods#file-replacement) system from Cobalt. You cannot put your files in the Atmosphere romfs for this. TOML files are not needed anymore, so make sure to update Cobalt beforehand.

# Old method (for archive purpose)
You'll need:
* [UABE](https://github.com/SeriousCache/UABE)
* [UABEA](https://github.com/nesrak1/UABEA)
* Hex Editor of your choice (HxD, 010 Editor, Imhex, Audacity, ...)

## Fixing dependencies
Using UABE, open your new bundle and navigate to the Dependencies. If you get an error saying "Failed (Compressed Bundle)", you can decompress the bundle first with UABEA.

You should see one or multiple entries with references to the CABs of addressable bundles in your project.

![Screenshot of dependencies](https://cdn.discordapp.com/attachments/345670285040680982/1122903667398414417/image.png)

From here, you'll need to identify which file in your project are associated to these CABs. Make sure to remember which relative File ID is associated to what file (In this case, File ID 1 is associated to CharaStandard.shader.bundle, and File ID 2 is associated to fallbackerror.shader.bundle).  
If you are dealing with shaders, make sure to take note of the Path ID they use in their bundle, too. For example, CharaStandard uses ``-3637526271425215770``.

Now, edit each of these paths to use the CAB from the same files but in the game's dump, save your file, and you're done with UABE.

![Edited dependencies](https://cdn.discordapp.com/attachments/345670285040680982/1122905576742076566/image.png)

Next, open your newly saved file with UABEA, press the ``Info`` button and navigate until you find your materials.

![Screenshot of the materials in the bundle](https://cdn.discordapp.com/attachments/345670285040680982/1122906014749032640/image.png)

Select one of them, press the ``Edit Data`` button on the right, and at the top should be something along the lines of ``0 PPtr<Shader> m_Shader``.  
Here is the part where the File ID and Path ID become relevant. You'll be changing these for the ones matching the shader you have used in Unity.  
In this case, I have used CharaStandard, so my File ID is 1 and the Path ID is ``-3637526271425215770``.

![Screenshot of the edited material](https://cdn.discordapp.com/attachments/345670285040680982/1122906868847743067/image.png)

Make sure to press ``Ok``, then repeat accordingly for each of your material.

When you're done, select ``File > Save`` in the menu bar, and close this window. Then go back to the main window of UABE, and do the same again.  
You can now close UABEA, and open your hex editor.

## Hex editing the platform byte

This step will probably be automated through tools down the road, but for now it needs to be done by hand.  
Open your favorite hex editor (I've chosen [010 Editor](https://www.sweetscape.com/download/010editor/)), and open the bundle you saved with UABEA.

You'll be looking for the platform byte, which is located a tad further than the second ``2020.3.18f1`` string (You can observe this in the ASCII view of your hex editor). What you are looking for is the 0x13 (which is 19, in decimal) value, which you'll change to 0x26 (38, in decimal).

![Screenshot of 010 Editor with the byte highlighted](https://cdn.discordapp.com/attachments/345670285040680982/1122908320458616852/image.png)

Once done, save your bundle one last time, and it is ready to be used in the game!

If you are replacing an existing model, you can now just use it with LayeredFS or as a Cobalt mod. However, if you are creating a new file for the game, you'll have to go through a [CBT](https://github.com/Raytwo/catalog_bundle_tool) session, which isn't covered here for the time being.