Here are some issues that you may run into while trying to follow the bundle creation guide.

> [!TIP]
> This is not an exhaustive list of issues and only meant to be a starting point! Some experimentation may be required on your part - feel free to add any issues/solutions here!

### Issue: My model seems invisible when being used in game

#### Check how Cobalt is reading in your bundle
If you're using an emulator like Ryujinx, you should try checking the console logs.

For example, here's what it looks like when the Pyra model is being loaded in
```
00:00:08.949 |W| HLE.GuestThread.42 KernelSvc OutputDebugString: Internal id: Assets/Share/Addressables/Unit/Model/uBody/Pyr0AF/c000/Prefabs/uBody_Pyr0AF_c000.prefab

00:00:08.949 |W| HLE.GuestThread.42 KernelSvc OutputDebugString: Internal path after: Unit/Model/uBody/Pyr0AF/c000/Prefabs/uBody_Pyr0AF_c000
```

Check if you used the right path for your addressable and compare it with what the game expects.

#### Check the hierarchy of your GameObjects

Using AssetStudio, check a bundle of the same type as what you are adding. For example, if you're adding a weapon, check how the game's weapon bundles are structured. 

For example, here is how an official weapon looks:

![image](https://github.com/Raytwo/Cobalt/assets/3914917/e802518f-cd53-485c-a29e-c599927f3deb)

And here is what an incorrect hierarchy could look like:

![image](https://github.com/Raytwo/Cobalt/assets/3914917/f77d5f21-54c3-437e-aef4-aab1f534c635)

You will need to [unpack your prefab](https://docs.unity3d.com/Manual/UnpackingPrefabInstances.html) to fix this.

#### Check the scale, offset, etc of your object
It might be somewhere far off center, or could be too small, or other issues like that.

### Issue: My model is all stretched out!

Does your model look something like this?

<img width="407" alt="image" src="https://github.com/Raytwo/Cobalt/assets/3914917/40688ebf-317d-4fe9-9dab-eea503092d46">

If so, make sure that the bone hierarchy of the prefab matches your model's. 

### Issue: Parts of my model disappear when zooming out/in
If you observe parts of your model disappearing, something like this
![image](https://github.com/Raytwo/Cobalt/assets/3914917/7c712371-e6f4-4cf2-b55b-e974ced651c2)
![image](https://github.com/Raytwo/Cobalt/assets/3914917/34a12b1e-22d3-4d23-8809-5395c4fcd9e1)

You should check the "Update When Offscreen" box on each of the meshes in the inspector
![image](https://github.com/Raytwo/Cobalt/assets/3914917/83d67c56-2e11-440c-8fce-26cb488ed454)


### Issue: I made some changes to my prefab, but they don't seem to show up even when I rebuild my Addressables Groups and reload the game

Make sure to apply any changes (what Unity calls "overrides") that you make to your prefab. Select your prefab in the scene, go to the inspectors, and find the Overrides dropdown. Then, you can apply your changes and rebuild.

<img width="1137" alt="image" src="https://github.com/Raytwo/Cobalt/assets/3914917/b9017e32-6430-487c-a0f7-e22364a53c4b">

To learn more about how this works, see [here](https://docs.unity3d.com/Manual/EditingPrefabViaInstance.html)

### Issue: No matter what fixes i apply to to my model it doesn't show up

please Make sure to keep an eye on capitalization in your bundle, prefabs that would be perfectly fine end up not being fine when they aren't properly capitalized. For instance, the "head" folder in the picture below absolutely needs to be lower case, and then make sure the custom prefab has an updated directory after changing it too.


![image](https://github.com/Raytwo/Cobalt/assets/149892592/4373aa79-d038-4a26-ace5-a8f7be1007db)
