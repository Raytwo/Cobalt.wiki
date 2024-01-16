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

