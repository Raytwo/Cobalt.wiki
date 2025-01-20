# Preparing your model (Vanilla model)
If you are going to edit a hair model from Engage, you will need to use ( AssetStudio ) to get the model from the game's files. If you are importing hair from another game or creating hair from scratch, start [here](https://github.com/Raytwo/Cobalt/wiki/Custom-Hair#preparing-your-model-external-model).

Make sure you specify the Unity version Engage uses, which is `2020.3.18f1`. Depending on which version of AssetStudio you are using, this may already be set for you.

![](https://github.com/kamui1999/Images/blob/main/Captura%20de%20pantalla%202025-01-11%20124717.png)

In `Export Options`, locate the option called **"Export all UVs as diffuse maps"**. You will need to export the model twice: once with this option enabled, and once with it disabled. 

![](https://github.com/kamui1999/Images/blob/main/Sin%20t%C3%ADtulo-1.png)

Then, you need to open Blender and import both models. One of them should come only 1 UV map, but with vertex colors, and the other with both UV maps, but without vertex colors.

![](https://github.com/kamui1999/Images/blob/main/Captura%20de%20pantalla%202025-01-11%20130711.png)

![](https://github.com/kamui1999/Images/blob/main/Captura%20de%20pantalla%202025-01-11%20130841.png)

What we need to do next is to transfer the vertex colors to the model that has both UV maps. First we select the mesh to copy to, and then select the mesh to copy from, as shown in the image below.

![](https://github.com/kamui1999/Images/blob/main/Captura%20de%20pantalla%202025-01-11%20134726.png)

Then we press **"F3"** and select the option **"Transfer Mesh Data"**, and then **"Colors"**

![](https://github.com/kamui1999/Images/blob/main/Captura%20de%20pantalla%202025-01-11%20131354.png)

![](https://github.com/kamui1999/Images/blob/main/Captura%20de%20pantalla%202025-01-11%20131403.png)

And with this, we should have set our vanilla hair with all the properties needed for it to work.

# Preparing your model (External model)
If you are going to work with hair that's not from Engage, you will need this "[Blender Template](https://github.com/kamui1999/Hair-Blender-Template/blob/main/Hair_Template.rar)". 




In the Blender project, you will find a head model. You will need to adjust your hair model to fit over it. For example, I adjusted Yunaka's twintails to match the the head shape.

![](https://github.com/kamui1999/Images/blob/main/Captura%20de%20pantalla%202025-01-11%20152717.png)

# Vertex Colors
These are the colors Engage uses for various purposes.

## Red Vertex Colors
This color is used for outlines. The bigger the red values are, the thicker the outlines will be. I recommend using `0.42` in the red channel as shown in the image below, since it is the average value for outlines found in the game.

![](https://github.com/kamui1999/Images/blob/main/Sin%20t%C3%ADtulo-2.png)

## Green Vertex Colors
Green is used for the intensity of the `Gradation Color`, which means the stronger the green value, the more the gradation color will be seen in that area. I recommend using the values shown in the image below.


![Sin título-3](https://github.com/user-attachments/assets/cc5daffb-8580-4dce-9efa-558729883419)


## Blue Vertex Colors
Blue is used for Engage hair gradients, which means the higher the blue value, the stronger the Engage gradient color will be. I recommend using the values shown in the image below.

![](https://github.com/kamui1999/Images/blob/main/Sin%20t%C3%ADtulo-4.png)


# Multi Texture
A multi texture is what the game uses for its illumination.
1. Red (Roughness)
2. Green (Metal)
3. Blue (Ambient Occlusion)

Every hair from the game uses the same multi texture, so we will need to work with the same texture added in the "Blender Template".


![Sin título-5](https://github.com/user-attachments/assets/ec989af9-51d7-4e63-9172-777f60d768aa)


To properly add this multi texture on your hair, I recommend following the next steps.

1. We will need to go to the "UV Editing" Workspace.
2. We must select our hair in "Edit Mode", ake sure you have "UV0" selected first, and then select all the hair with "A" on the keyboard. 
3. We have to select "UV" and then the option "Project from view"


![Sin título-6](https://github.com/user-attachments/assets/4a1785b8-50fb-49be-8fec-b2f8051efc54)


If all the previous steps were followed correctly, we should see the new UV Map on the multi image. What we need to do next is to reduce the scale of the hair UV Map and leave it the pink part of the image.


![Captura de pantalla 2025-01-14 144010](https://github.com/user-attachments/assets/1bcea4d0-b048-456e-bed8-07ef49ac4bbd)


![Captura de pantalla 2025-01-14 144031](https://github.com/user-attachments/assets/41870aec-04e0-4816-9da8-f27ae3bac7ec)


Then we will need manually select all the faces that will act as the dark lines of the hair, and place them in the red zone of the Multi texture.


![Captura de pantalla 2025-01-14 144251](https://github.com/user-attachments/assets/71cd48bb-fcb2-4ebf-9747-55ed280b0369)


![Captura de pantalla 2025-01-14 144302](https://github.com/user-attachments/assets/b74bf209-7bff-4e7c-b03f-2576d2625a09)

