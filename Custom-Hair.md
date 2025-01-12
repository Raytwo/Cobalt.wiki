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
If you are going to work with hair that's not from Engage, you will need this "[Blender Template](https://github.com/kamui1999/Images/blob/main/Hair_Template.rar)". 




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