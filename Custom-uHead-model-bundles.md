This guide is about making uHead models from scratch in the unity project, with this, you will be able to have an insane amount of control over what heads look like, with lots of tools at your disposal.

I'm going to explain the process of importing heads, making animations, making eyes work, making mouths work, and the materials and shaders.
This guide is intended to be followed even if you nothing about this at all, for example if you used the template and have no idea how that works either, you can still follow this guide with no trouble. I will explain some things but know that its not necessary. 

### What you'll need beforehand.

-Code Folder for Cobalt (https://cdn.discordapp.com/attachments/1065367994886262786/1216133692272152627/Code.rar?ex=65ff47c2&is=65ecd2c2&hm=98e3b06e1e0bde0f7ce143176f4d3e0b7d6c230d80ba5e73c498ca605c00ebe5&)

-CharaEye Shader (https://cdn.discordapp.com/attachments/1065367994886262786/1216133912481501304/CharaEye.shader?ex=65ff47f7&is=65ecd2f7&hm=3988c7e5b47c28020fa98360ee4867a330cbf8a6a38c23b3984fc9b2ed94c870&)

-Eye Decals (https://cdn.discordapp.com/attachments/1065367994886262786/1216093980467396719/Eye_Decals.rar?ex=65ff22c6&is=65ecadc6&hm=b6cadeb3ca698f0cd8bbe46386e2a5d592239a46146aee35411a4dfeaa054535&)

-Gradients such as Gradients_Skin, Gradients_Hair and Gradients_Eye (https://cdn.discordapp.com/attachments/1065367994886262786/1216133912481501304/CharaEye.shader?ex=65ff47f7&is=65ecd2f7&hm=3988c7e5b47c28020fa98360ee4867a330cbf8a6a38c23b3984fc9b2ed94c870&)

-Hair Multimap (https://cdn.discordapp.com/attachments/1065367994886262786/1216134459607482428/uHair_h554h_Multi.png?ex=65ff4879&is=65ecd379&hm=38b23196fa1c56d954cbd331010e2095dd75a86f963a221bf7e4e97097d38d18&) 

-This can be used with any hair that uses CharaHair

### Beginning

For this example, we're going to use Panette's head and get rid of her cat eyes to make her normal.

Search up what head you're going to use in the Assettable. They're what the Japanese names would be in English, so someone like Panette, would be Panetone.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/7f733b81-ee2d-4a5c-9bc0-e04f67bc7424)

Search up the uHead Bundle name in your dump folder.
![image](https://github.com/Raytwo/Cobalt/assets/149892592/f733c853-0f1c-4f02-9b90-9bc94a4ed060)

Now we can use Assetstudio to rip this model (we dont have to open it, just need to drag the FBX to the project)
Use this version of Assetstudio https://cdn.discordapp.com/attachments/1126959035908886619/1133843336176861295/FE_Engage_Asset_Studio.rar?ex=65fb38e5&is=65e8c3e5&hm=885c7c4d027ff1f370dd6a0507bf037d99fdd6e7bac0353a0e3a46ef4f51bcc0&

Make sure to press this specific option, otherwise we will not be able to get the necessary animations for the uHead.
![image](https://github.com/Raytwo/Cobalt/assets/149892592/0a817a3c-dcb6-447c-a4c3-ae2c8b4d877e)

Since its a new bundle, we need to give the uHead a new number. Any number for new bundles is fine, as long as it fits aligns with the naming of bundles of the same type.
Now, we can move on to the next part.

## Setting up the folder hierarchy

![image](https://github.com/Raytwo/Cobalt/assets/149892592/3f47a2f2-c0f0-4e14-9277-c2d1817e48ea)

Here is the folder hierarchy for uHeads. We're going to choose to go with uHead_c019 for this case.
Drag the FBX file into the Prefabs folder, and don't worry if it looks messed up, this is normal.
We need to change some settings for the uHead, these are what the settings will be when you first import it.
 
![image](https://github.com/Raytwo/Cobalt/assets/149892592/9970bd7e-72ad-485e-a373-2869fbe3c51c)

We'll need to change it to this, please put what I colored red.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/1647c003-afb6-495f-9e9f-109b7c73a36d)

Navigate to the materials section, and press the following.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/f712ed60-f762-4348-a622-4514453e23cd)

Navigate to the Rig tab, the settings will appear like this.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/0b7dbbd3-75d0-419c-9ef1-c3ba9ae95655)

Change the setting to the image below.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/f69dad61-bbd4-4d05-9d6b-6bb6e2983cd6)



## Extracting Animations, and the Animation Controllers

We have the generic animations for the head included in the FBX, but now we'll need the specific animations for the head, as well as the things that tell them what animations are which. This part has a good amount of dragging and dropping, so make sure to be careful what you're dragging.
We can use the software AssetRipper to extract these things, which can be downloaded here.
 
https://nightly.link/AssetRipper/AssetRipper/workflows/publish/master/AssetRipper_win_x64.zip (Windows)
https://nightly.link/AssetRipper/AssetRipper/workflows/publish/master/AssetRipper_mac_x64.zip (Mac)
https://nightly.link/AssetRipper/AssetRipper/workflows/publish/master/AssetRipper_linux_x64.zip (Linux)

When opened, it should look like this.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/f897737b-f898-4c2e-ba88-5c32c0cd8d9e)
Make sure to follow these steps

![image](https://github.com/Raytwo/Cobalt/assets/149892592/96fe3051-e3cc-4cb6-a0c4-4ed575c85db2)

We need to change the version for AssetRipper which can be done here. (Do not worry about the "Static Mesh Separation" checkbox.)

![image](https://github.com/Raytwo/Cobalt/assets/149892592/4216e785-10a8-4f62-93bc-5e6e0fd10ba1)
![image](https://github.com/Raytwo/Cobalt/assets/149892592/de2c8788-a1f8-4bdc-b82b-ba8133b0bec8)

Now click Save, and go to Open File.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/645e823a-adb8-4ca2-adb0-7f0903c09cf7)

Lets go back to where we copied our bundle to, and select the Bundle.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/8280de87-db89-4034-827f-eb5daced0000)

Click on view loaded files. 

![image](https://github.com/Raytwo/Cobalt/assets/149892592/41eea1eb-5a0c-49f0-a704-76c7160e7a49)

Select Export all files.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/df4d9901-2018-445f-b5b0-895384ddc21e)

Put the output to our Animations Folder.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/01d8d6b5-721b-4efa-9cdc-bb6f79baf8e9)

Your output folder should look like this.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/fda669a5-96bd-4585-aecb-b1d703f05c7c)

Now we have our Animation controllers, Override Controllers, and animations for the face at our disposal.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/8f1896d0-c492-4710-9f91-3275a5e49f72)

Drag The AC_Face and AC_Face.meta Controllers to the project tab here.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/d5e49b8d-c9cf-4442-b1da-e613682a4912)

Do the same with AOC_Facial_c453.overrideController and AOC_Facial_c453.overrideController.meta

![image](https://github.com/Raytwo/Cobalt/assets/149892592/fcc9ae7e-17c6-4c56-9b21-6c9ea238b766)

Now, go to AnimationClip, drag all of the animations to the project tab here.
(If you do not have the 000 animations included within the previously imported head fbx, then you should import all of the animations.  Otherwise, you would leave out the 000 animations, and use the ones within the head fbx instead.)

![image](https://github.com/Raytwo/Cobalt/assets/149892592/7885c8c2-cba1-472c-8461-1c46b2fa3827)

Drag the uHead_c453Avatar.asset and uHead_c453Avatar.asset.meta files to the project tab here.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/c246feeb-24cd-4592-a8f2-23181f4896df)

The Folder should look like this.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/ed3d1aca-26bc-4a88-b20f-20b73ee54449)

If you opened the FBX, it should look like this instead.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/608f1288-87cd-4b0f-95cb-8f1b10a57a3b)

We need to get the model looking little closer to the base game so we can see the animations better. The materials need to be properly assigned; they need to have these shaders. 
Drag the Albedo and Multi into your Materials folder.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/8e16b8bf-4e56-4e3a-bd0a-b2e0d36e8df0)

![image](https://github.com/Raytwo/Cobalt/assets/149892592/fb844d99-3174-4b3c-8362-399259c4be00)

![image](https://github.com/Raytwo/Cobalt/assets/149892592/3a4266fb-ff07-4fd0-b5e2-2eeaec47ea2a)

![image](https://github.com/Raytwo/Cobalt/assets/149892592/8aab3313-0aa8-4dab-93fb-342581048ece)

![image](https://github.com/Raytwo/Cobalt/assets/149892592/fa4d51d2-dd8e-4279-a86f-c70548ad0b4f)

Please reference the images below for the Materials. The Albedo and Multi will differ if you use a head other than Panette's, since everyone has a unique Texture.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/2168cc81-45aa-474a-9051-748c069d443e)
![image](https://github.com/Raytwo/Cobalt/assets/149892592/4a6d2211-e2c1-410e-a963-305a1bd8486e)
![image](https://github.com/Raytwo/Cobalt/assets/149892592/26b9dda3-97ad-4768-8df1-3647252e565d)
![image](https://github.com/Raytwo/Cobalt/assets/149892592/34d4cf6f-499d-44b3-989e-9b31459d1058)
![image](https://github.com/Raytwo/Cobalt/assets/149892592/1e237400-8043-44ac-832f-443f4391aa6e)

If you changed the uHead materials to use the Albedo and Multi, and/or the correct settings above, then the shader will automatically set the textures for your head to be viewed in the Inspector Tab.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/b0351517-ebb3-4aa8-be0a-5f6ffd2d36b1)

Double click on AC_Face, and make sure you are in 'Base Layer'

![image](https://github.com/Raytwo/Cobalt/assets/149892592/d5870af4-46f4-4b41-9320-239a05c54972)
![image](https://github.com/Raytwo/Cobalt/assets/149892592/706b4c33-be66-47b2-9e4f-292ee3459ecc)


We need to drag the 000 animations (underlined in red) to their matching entry (underlined in blue). They need to correspond to the naming. 
There is one exception to this, the "Beaten" entry should use the "Pain" Animation.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/0cd6e907-35d4-40c4-8fdb-62e6254743df)


Now that we've matched them all, we need to go to the LipA layer, and select the corresponding animation for it. Click on the LipA layer

![image](https://github.com/Raytwo/Cobalt/assets/149892592/5aa4e995-1121-412f-a5c8-c0e310f413f3)

Now do the same for LipI, LipU, LipE, and LipO

![image](https://github.com/Raytwo/Cobalt/assets/149892592/4c7cb99a-ba30-4f58-a4ec-c692a8bbcab4)

Now that we assigned the 000 Animations, we need to select the Animations that the face has for its own. click on AOC_Facial_c453

![image](https://github.com/Raytwo/Cobalt/assets/149892592/f758c766-b0e0-4d4c-8675-1a9d274449dc)
![image](https://github.com/Raytwo/Cobalt/assets/149892592/7f527ece-2cb6-46c4-b7b2-91e6d81df06f)

We now have to match each animation, with the animations we pulled from AssetRipper. 

![image](https://github.com/Raytwo/Cobalt/assets/149892592/c2c982bf-f1a4-43e1-bebe-1c70f4a6f7b3)

It should look like this.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/448a2b40-373c-47e7-88c2-425a469b0c77)

## Assigning Proper Avatar in the Scene

Drag your uHead in the Scene

![image](https://github.com/Raytwo/Cobalt/assets/149892592/582bb728-09bc-40f8-907d-65a36115b792)

Drag the avatar you extracted with assetripper and assign it to the uHead in the scene, and drag AOC_Facial_c453 to the Controller tab, then click Apply Root Motion.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/fcd9497e-a304-4123-8251-6a988cc3a5b2)

If you've done these steps correctly, you can check if the Transforms are correct by selecting an animation that is not c000 (In our case, it's c453) and dragging the object from the scene to it.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/c0534248-ae85-4a09-b3e1-64aaf7766364)

![image](https://github.com/Raytwo/Cobalt/assets/149892592/89587467-ffeb-4303-88c1-e3bcd57ee665)

## Assigning Scripts for the Eyes

Drag EventCharacterMouthController from the bridge folder in the code Folder from Cobalt onto to uHead in the Scene like this:

![image](https://github.com/Raytwo/Cobalt/assets/149892592/f4c06105-4ec8-4593-afa0-9bea28194e3f)

Drag LookAtIKRotationLimit_Bridge from the bridge folder in the code Folder from Cobalt onto the uHead in the Scene like this:

![image](https://github.com/Raytwo/Cobalt/assets/149892592/304f288c-b7b8-4a0c-9826-75c90b923156)

Drag LookAtIK from the RootMotion folder in the code Folder from Cobalt onto the uHead in the Scene like this:

![image](https://github.com/Raytwo/Cobalt/assets/149892592/eb9e602c-e5d7-463b-a0c1-3cfe18519061)

The object selected in the scene should look like this: 
![image](https://github.com/Raytwo/Cobalt/assets/149892592/e8ae44fd-f816-4a11-af87-c27ae281e32e)

Now we'll need to add the eye scripts to the eyes, and adjust the settings.
Go here in the uHead object from the scene:
![image](https://github.com/Raytwo/Cobalt/assets/149892592/af6c3f64-4d0a-406c-9d3b-db5835771027)
![image](https://github.com/Raytwo/Cobalt/assets/149892592/87dfb3ae-b38c-4e3c-89a7-8911389d51a2)

Change this value from 0 to 2.
Now, navigate to the scene hierarchy, and go here 
![image](https://github.com/Raytwo/Cobalt/assets/149892592/5b7feaf7-e68f-4d9d-8654-b722d476b537)

Drag them to to Eyes, and put l_eyeball_jnt into element 0, and r_eyeball_jnt eyeball into element 1
like this 
![image](https://github.com/Raytwo/Cobalt/assets/149892592/8b0fdd5f-a0f5-4449-a2c6-bde9cef91577)

![image](https://github.com/Raytwo/Cobalt/assets/149892592/c2695357-a496-4598-b311-34c4f34337fa)
Now drag the uHead scene object here like above.
Your uHead in the scene's settings should look like this.
![image](https://github.com/Raytwo/Cobalt/assets/149892592/10345238-7a3c-4d9b-86f7-7f41ccb1f1df)

Now we have to tweak the settings. The following image is an example of how this specific uHead's values look.  You can use UABE to determine what the values of another uHead should be if necessary.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/d4d03151-1ce3-474a-95b0-bacb68eeedc4)


Now that the settings are complete, we're right at the finish line! 
Drag the uHead from the scene into the project tab like this.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/7802ef8d-05ca-4ae9-9420-7e8174647116)
![image](https://github.com/Raytwo/Cobalt/assets/149892592/1d1a2f2b-1f6f-48b9-869a-49a007a44a00)

Select Original Prefab

Use UABE to extract the material values from the original head, in order to determine how you should setup your material values in Unity.

Make certain that the eye highlight materials' "Color White" field is set to 1,1,1,1 (Fully White), regardless of what the extracted material values say, or else they will look incorrect ingame.

To know more about making Custom Bundles to be used in game, please refer to https://github.com/DivineDragonFanClub/Lythos/wiki/Custom-models-(Unity)

Pat yourself on the back, you completed the guide!

![image](https://github.com/Raytwo/Cobalt/assets/149892592/214cf185-02d8-4c5c-aebf-2198c19ce96a)

![image](https://github.com/Raytwo/Cobalt/assets/149892592/70495677-77cb-4457-8380-b46fc438629a)



## End, and Important Information.

If your material is for the eye color, not the highlight, then it should be completely white (1,1,1,1). However, this does not apply for emblems, in which case you should consult the values of the original vanilla material.
Make sure to keep it white if you're making normal eyes, it will look different in-game if it's not these values.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/fc53ae5d-ce51-4955-ac01-c1e684fb65d3)

Males and Females share the same EyeBase, but not the same EyeDecals, or EyeHLDecals.

Please note your uHead will probably have different settings, since all eyes are different. You will need to find them in the LookAtIK scripts in the original bundle with UABE if something looks off.
To find these, here's a picture to help you find what you're looking for.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/656e325f-d210-4867-9856-1144c02c019a)

**If you are editing a uHead in Blender, you'll need to do these steps to ensure EyeHL and Mucous Vertex groups are correctly implemented.**

EyeHL & mucous meshes are missing vertex groups and need to be parented.

Easiest way to give them the vertex groups is this tool: https://mmemoli.gumroad.com/l/tOKEh [ can pay or just put in 0 to get it for free ]
In the Mesh Data Transfer panel, use the face as the Source, click the teeth / eye mesh, and click to transfer vertex groups.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/1ee2e1f5-352d-4b73-8964-f9aca7674510)

If this is not in c_root_jnt Vertex Group for your EyeHL, or your EyeHL has no Vertex Groups, it means Blender didn't import them with the mesh. 
After that, it's a matter of parenting them to the proper bones.

FIXING EYEBALLS
Drag the RotationLimitSpline script into the l and r_eyeball_jnt