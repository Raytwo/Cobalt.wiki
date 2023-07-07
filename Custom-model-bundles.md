So, you need to make a new model bundle and you don't know how. Not a problem.

Keep in mind some installation and organizational steps are skipped for now to get the most interesting part of the guide out first.

Everything has been performed on Unity ``2020.03.18f1``, the same version as Fire Emblem Engage, for compatibility reasons. To download it, go [here](https://unity.com/releases/editor/archive#download-archive-2020) and then scroll down to the `Unity 2020.3.18` section.

This page will assume you have already installed the ``Addressables`` and ``Universal Render Pipeline`` packages in your project through the Package Manager.

## Changing your project settings

Before importing your model, open the Player settings by selecting ``Edit > Project Settings`` at the top of Unity's window. Then pick the ``Player`` category on the left.

Scroll down to the "Optimization" group, and make sure to uncheck ``Optimize Mesh Data``.

![Screenshot with Optimize Mesh Data being highlighted in blue and unchecked](https://cdn.discordapp.com/attachments/345670285040680982/1122886717842669620/image.png)

## Importing your edited model

Import your rigged FBX in your Unity project by dragging it in the Assets directory.

Select your new asset, set the ``Optimize Mesh`` dropbox to ``Nothing`` and uncheck the ``Convert Units`` box in the inspector on the right. When you're done, click on the ``Apply`` button at the bottom to confirm the changes.

![Screenshot of the Inspector with the changes applies](https://cdn.discordapp.com/attachments/345670285040680982/1122885461283721256/image.png)

## Making it a bundle

Create the ``Share/Addressables`` directory hierarchy under Assets in your project filesystem if it does not exist already.

![Screenshot of what the directories should look like](https://cdn.discordapp.com/attachments/345670285040680982/1122887885180387390/image.png)

Once done, you need to replicate the directory hierarchy of the game for the prefab of your choice. Explaining how to figure this out is slightly difficult, but using [CBT](https://github.com/Raytwo/catalog_bundle_tool) to dump a similar prefab and looking at the ``internal_path`` can be helpful.

Example: for Corrin's amiibo outfit, ``Unit/Model/uBody/Cor0AF/c000/Prefabs/`` is one such directory you can make.

![Screenshot of the directory hierarchy from the example](https://cdn.discordapp.com/attachments/345670285040680982/1122889323222675482/image.png)

Now, drag your FBX asset from the ``Assets`` directory to a Scene in your project, and make sure to give it the same name as the ``internal_path`` (or a made up one if you intend to add the file to the game). For our example, you'd pick ``uBody_Cor0AF_c000``.

![Screenshot of the scene with the model imported](https://cdn.discordapp.com/attachments/345670285040680982/1122895734996467862/image.png)

Once done, drag the root GameObject of your bundle, and drop it in the directory you made previously.

![Screenshot of the asset in the correct directory and the proper name](https://cdn.discordapp.com/attachments/345670285040680982/1122891005239251046/image.png)

## Assign an Address to your bundle

Due to the game using the Addressables system (You may have noticed the ``Catalog.json/.bundle`` file in your dump), your bundle needs to be assigned an Address so the game is able to call it.

Select your freshly made bundle, and at the top of the Inspector you'll see a "Addressable" checkbox. Toggle it on, and then assign it an address fitting for its purpose.

To keep up with our Corrin example, your Address would be the ``internal_path`` used in the catalog, so ``Unit/Model/uBody/Cor0AF/c000/Prefabs/uBody_Cor0AF_c000``.

![Screenshot of the Address being assigned](https://cdn.discordapp.com/attachments/345670285040680982/1122892782089015416/image.png)

## Organizing your bundle for the game

Assuming you dumped an existing model to make your edits, your bundle should already have the proper hierarchy and GameObjects (most notably, the boneset).

Double click on your bundle, look at the Hierarchy (left dock) and make sure the base boneset (physics bones are optional) is present and correctly named for the animations to work properly. Meshes usually go under the ``meshGP`` object, but this is not mandatory.

![Screenshot of a correct Hierarchy](https://cdn.discordapp.com/attachments/345670285040680982/1122894226678632448/image.png)

## Assigning game shaders to the materials

[Here](https://cdn.discordapp.com/attachments/1065612171578462278/1123685325475164171/EngageShaders.unitypackage) is a link containing the CharaStandard and fallback shaders. (These were made Raytwo. If you need other shaders, for now you will need to learn to make them yourself. A guide to make them will be written later.) 

With Unity open, double-click on the package to install them. Then, make sure the shaders are marked as Addressable with the same path and address as in the game.

Select one of the meshes in your bundle so you can see its components in the Inspector. By default, the Standard shader is assigned, so we'll need to change that.

Look for the Shader you'd like to apply in your project (we'll use CharaStandard here) and drag it on the Shader dropdown of the material in the Inspector.
Assuming you did it right, you should see the following:

![Screenshot of the shader being assigned](https://cdn.discordapp.com/attachments/345670285040680982/1122897639554424842/image.png)

You can now display the properties of the Shader by clicking on the > symbol on the right of the dropdown, and assign textures and colors accordingly.  Because there is currently no way to preview the material, refer to the materials of existing bundles for examples of values.

![Example of a material with some textures set](https://cdn.discordapp.com/attachments/345670285040680982/1122898403731439676/image.png)

If your Material is grayed out and you can't change its shader, select your asset, go to ``Edit Import Settings > Materials`` and change the ``Location`` option to ``Use External Materials (Legacy)``

![Example of how to unlock materials for editing](https://github.com/Raytwo/Cobalt/assets/3914917/fc9830fa-c118-4276-8bcc-b8e7f64763b1)


## Generating the files

Now that your bundle is ready to be created, visit the ``Addressables Groups`` tab at the bottom, pick the ``Build`` menu and generate a new build using the default script.

![Screenshot of the menu](https://cdn.discordapp.com/attachments/345670285040680982/1122899924003065896/image.png)

Once that is done, open the ``File > Build Settings`` window and press the ``Build`` button. Save the project in a location of your choice.

![The window](https://cdn.discordapp.com/attachments/345670285040680982/1122900289742184649/image.png)

If a window with your exported project opens, congratulations! The files are in the ``ProjectName_Data`` directory.