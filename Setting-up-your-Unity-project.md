> [!NOTE]  
> For compatibility reasons, you must use Unity ``2020.03.18f1``, which is the version that Fire Emblem Engage uses. 
> To download it, go [here](https://unity.com/releases/editor/archive#download-archive-2020) and then scroll down to the `Unity 2020.3.18` section. This guide is written with the assumption that you have downloaded and installed the editor, alongside Unity Hub.

## Creating the project

Start by opening up Unity Hub, which is the following:
![Unity Hub](https://cdn.discordapp.com/attachments/345670285040680982/1133782145568096256/image.png)

Select the ``New project`` button, then at the top of the popup window, select the version of the editor (should be ``2020.3.18f1``).  
Navigate to the ``Core`` category on the left and pick ``3D`` in the list of templates. Then, give the project a name of your choice.

![New project](https://cdn.discordapp.com/attachments/345670285040680982/1133782885434933399/image.png)

Upon confirmation, Unity will open and generate a default project based on your choices.

## Installing the necessary packages
You will need to install the ``Addressables`` and ``Universal RP`` packages.

To do so, navigate to ``Window > Package Manager`` in the top menu. A popup window will open up with a list of default packages that came preinstalled with your project. 

In the top left corner, you should see a ``Packages: In Project`` dropdown. Click on it, and then pick ``Unity Registry``.

Scroll through the list and find the ``Addressables`` package. Click on it, and then in the bottom right corner, click ``Install``. The installation will take some time.

Then, repeat the same for the ``Universal RP`` package.

![Screenshot of the Package Manager](https://cdn.discordapp.com/attachments/345670285040680982/1133784597797273670/image.png)

## Preparing your project for Addressables
Navigate to ``Window > Asset Management > Addressables > Groups`` to get a new window to show up. Feel free to dock it at the bottom near Project and Console, as you will use it often.

Click on the ``Create Addressables Settings`` button to get started, then right click on the new ``Default Local Group`` and choose ``Rename``, and rename it to ``fe``.

![Renamed group](https://cdn.discordapp.com/attachments/345670285040680982/1133787214493524098/image.png)

In the ``Inspector`` (docked to the right by default) are the properties of your Addressable Asset Group. Look for the ``Advanced Options`` collapsed menu and click on the arrow to expand it.

> [!IMPORTANT]  
> Change the following options:
> * Bundle Mode: Pack Together -> Pack Separately
> * Bundle Naming Mode: Append Hash to Filename -> Filename
> (These changes will be saved automatically.)

## Preparing the directory hierarchy

Going back to the Project window (usually docked to the bottom), you should see your project's hierarchy on the left.  
Right click on ``Assets`` followed by ``Create > Folder`` and make a new folder called ``Share``. Repeat the process in your new folder but this time call it ``Addressables``.

![Folder hierarchy](https://cdn.discordapp.com/attachments/345670285040680982/1133790478672859276/image.png)

Going from here, you can reproduce the hierarchy of the game's ``Switch`` directory for any file you want to replace/create for modding!

Here's an example to replicate Corrin's bundle in your project:

![Folder hierarchy for Cor0AF](https://cdn.discordapp.com/attachments/345670285040680982/1133790907636916234/image.png)

> [!IMPORTANT]  
> Your directory hierarchy will be used to generate the output path of your bundle, so be accurate.

## Assigning an Address to FallbackError

As a last step before proceeding, you'll want to make sure to assign an address to `FallbackError`, which is why you had to install the ``Universal RP`` package.

Navigate to the ``Packages`` directory in your project and find FallbackError.shader in ``Universal RP > Shaders > Utils``.

![The shader in question](https://cdn.discordapp.com/attachments/345670285040680982/1133803604331995247/image.png)

While selected, the Inspector (docked on the right) will display a greyed out ``Addressable`` textbox. Enable it with the checkbox, and set the field to ``Shaders/Utils/FallbackError.shader`` so that it gets bundled and depended on when building your project. After editing the field, click out of it to save your change.

This will become relevant in the next part of the guide which, assuming you want to make a new prefab to mod the game, will be found [on the following page](https://github.com/Raytwo/Cobalt/wiki/Custom-model-bundles)!