First you wanna export the Albedo texture using UABEA and then open it up in paint.net

![image](https://github.com/Raytwo/Cobalt/assets/40075740/c7fdb790-85f8-4952-ac86-ab3bc8514cd3)

Then you wanna highlight and copy all the skin part onto a new layer

![image](https://github.com/Raytwo/Cobalt/assets/40075740/2293c9bf-2bad-4ff6-abf8-0e53c1e8fb4d)

Then you wanna use the magic wand with tolerance slider set to 0% and using flood mode and find the biggest single color piece at the center of the face. It'll either be exactly the skin color in the assettable or really close to it.

![image](https://github.com/Raytwo/Cobalt/assets/40075740/5ab0d4f4-5ff6-476f-9bea-a4fd34cee1b1)

I like to make a new layer and paintbucket this selection to pure white (#ffffff) for later.

![image](https://github.com/Raytwo/Cobalt/assets/40075740/d960bb33-6f8c-47be-b005-2968279ec811)

Now go back to the copied skin layer, and take the recolor tool, you want to set the hardness slider to 100% and tolerance slider to 100% as well, and then make the brush size super big at 2000. You can leave the spacing slider as is. You also want the selected color to be pure white (#ffffff). Then finally, hover the tool over the pure white layer we made earlier so you know its being exact, and click.

![image](https://github.com/Raytwo/Cobalt/assets/40075740/a8faafb8-4927-4b43-a306-3b3c7a45cce5)

Now the texture is centered around white and will work properly. Feel free to delete the white layer we used for guidance and merge the now edited skin layer down.

![image](https://github.com/Raytwo/Cobalt/assets/40075740/3963b637-5281-4a61-8285-66cd069d2cc5)

Then go ahead and File > Save As and name it something different, i tend to just add whiter to the end.
![image](https://github.com/Raytwo/Cobalt/assets/40075740/f6464496-8eb5-43a8-8d57-7edcd3d527db)

Now that our new texture is saved, we just have 2 little things left. In UABEA, go to the MtSkin asset and click Edit Data. Scroll down to where it says "_Makeup" and set the value below to 0. This is what stops the model from adopting the color in the assettable. Hit the Ok button and that change will be done.

![image](https://github.com/Raytwo/Cobalt/assets/40075740/a013e766-1fbe-4f9a-a075-1776d6914b31)

Then scroll back down to the Albedo texture and select it, Plugins > Edit Texture > Ok > Load and then select the new white texture you've made. Click Save, and then you just do the standard file saving. At the top File > Save, close this window, Main Window, File > Save/Save as and then thats pretty much it.

###### Credits 
Thank you to [Princess Blucy](https://github.com/princessblucy) for writing this page!