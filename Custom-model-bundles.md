So, you need to make a new model bundle and you don't know how. Not a problem.

Keep in mind some installation and organizational steps are skipped for now to get the most interesting part of the guide out first.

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

Example: for Corrin's amiibo outfit, ``Unit/Model/uBody/Cor0AF/c00/Prefabs/`` is one such directory you can make.

![Screenshot of the directory hierarchy from the example](https://cdn.discordapp.com/attachments/345670285040680982/1122889323222675482/image.png)

Now, drag your FBX asset from the ``Assets`` directory to a Scene in your project, and make sure to give it the same name as the ``internal_path`` (or a made up one if you intend to add the file to the game). For our example, you'd pick ``uBody_Cor0AF_c00``.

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