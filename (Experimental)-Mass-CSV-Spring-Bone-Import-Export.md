I have some experimental updates for the spring bone workflow. 

Get it here:
https://github.com/DivineDragonFanClub/pyra-costume/raw/spring-manager-stuff/Resources/unity%20packages/MassExportv4.unitypackage

Read carefully as things have changed:

1. Spring Job Manager properties can now be saved and restored in the CSV process now. I believe I have covered all the fields actually used by the game.
2. We now have "Mass Save Prefab CSVs" and "Mass Load CSV and Setup". They live in the respective Save and Load menus.

Some operational details:

For these features to work, the names for the manager GameObjects must be _unique_. That is currently how we know which manager is for which GameObject.

# CSV Improvements
![image](https://github.com/Raytwo/Cobalt/assets/3914917/edb3d342-cdeb-4bd7-a4cf-9d6cf1dae26e)

## Mass Save Prefab CSVs
1. Select the root of your prefab/GameObject (double check that the Prefab Root is set correctly) that you want to save spring bones for. 
2. For now, also ensure the `Spring bone root` is set to something. This step will be removed in the future.
3. Click the "Mass Save Prefab CSVs". You only need to choose a folder to save your CSVs in - they will be automatically named. I suggest you make a new folder for this, such as `Dynamics`.

## Mass Load CSV and Setup 

1. Select the prefab/GameObject (double check that the Prefab Root is set correctly) that you want to load spring bones into. 
2. For now, also ensure the `Spring bone root` is set to something. This step will be removed in the future.
3. Click "Mass Load CSV and Setup " and choose the folder that has all the CSVs you want to restore. 

Other changes:
- When loading bones, previous bones/managers are deleted now so, no more duplicate bones/managers! Just load whenever you want without having to clean up your components.

# Using spring bone information from other bundles 
This feature lets you load in a bundle (including from the base game) into the editor as a GameObject. You can then use that GameObject and get spring bone information from it.

This does assume you have a Unity project setup (https://github.com/Raytwo/Cobalt/wiki/Setting-up-your-Unity-project)

## Getting the spring bone information
0. Install the package.
1. Create a new folder in your Unity project, called `StreamingAssets`.
2. Put the bundle whose spring bone information you want to steal in there. 
3. Create a new scene (basic, if asked which one)
4. Create an empty (GameObject).
5. Add the `LoadBundle` script in the `Scripts` to the GameObject
6. Click on the `Load Prefab from AssetBundle` button, and then choose your bundle. 

The model will now be loaded into the scene. 

1. Select the root of the model.
2. From the menus, choose UTJ -> Spring Bone Menu
3. Dynamics CSV -> Save
4. `Mass Save Prefabs CSVs`
5. Create a folder called `Dynamics` and choose that.

Now you will have CSVs for all the spring bone information. 

https://github.com/Raytwo/Cobalt/assets/3914917/63b19c09-0929-43cf-994a-797f19d69c37

These can be mass loaded onto your custom prefab when you're ready.

## Preparing the model for the spring bones
> [!CAUTION]
> This section contains some speculation which hasn't fully be confirmed yet.

When importing spring bone setups into your model, the scale of your model is important! In particular, your model's scale needs to match the scale where you got the spring bone information from.

For example, if you matched the costume size to the provided [base female model](https://github.com/DivineDragonFanClub/pyra-costume/tree/master/Resources/baseFemale) (or a similar sized model), you need to make the scale `0.01` when exporting the FBX from Blender.
![image](https://github.com/Raytwo/Cobalt/assets/3914917/c54c8734-1344-48f7-a1da-d759aaaa7fd4)

If you do not do this, you will end up importing a huge model.
![image](https://github.com/Raytwo/Cobalt/assets/3914917/b3b781e0-a050-47b4-b8da-891097f8f415)
(The selected GameObject is the correctly sized Pyra. You can't even see it on screen.)

This will end up messing up any spring bones physics you import, because the game's spring bone physics are defined on the scale of the small pyra model, not the large one. While the imported values themselves will be correct, the spring job properties will be messed up.

<img width="631" alt="image" src="https://github.com/Raytwo/Cobalt/assets/3914917/44a04e72-d292-4106-8e34-6eba160fcde6">
(Just an example, but, the smaller values are the correct ones.)

In game, while the model will seemingly import correctly, it is actually way too large. Spring boned items will look stiff and seem to not have spring bones applied to them. In fact, there are there, but the since the scale is incorrect, they will not function like the original model you got the spring bone setup from.


