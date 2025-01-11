# Getting Ready your model (Vanilla Model)
If you are going to edit a hair from the game you will need to use ( AssetStudio ) to get the model from there.
**"You can ignore this step if you are using an external hair from the base game".**

Make sure you Specify the Unity version Engage uses.

![](https://github.com/kamui1999/Images/blob/main/Captura%20de%20pantalla%202025-01-11%20124717.png)

In Export Options make sure to check and uncheck the option **"Export all UVs as diffuse maps"** because you will need to export the model twice, one with this option and the second time without it. 

![](https://github.com/kamui1999/Images/blob/main/Sin%20t%C3%ADtulo-1.png)

Then you need to open Blender and import both models. One of them should come only 1 UVs maps but with Vertex colors and the other with Both UVs maps and without vertex colors.

![](https://github.com/kamui1999/Images/blob/main/Captura%20de%20pantalla%202025-01-11%20130711.png)

![](https://github.com/kamui1999/Images/blob/main/Captura%20de%20pantalla%202025-01-11%20130841.png)

What we need to do next is to transfer the vertex colors to the model with both UVs maps, First we must select the mesh of Destination and then select the mesh of origin as shown in the image below.

![](https://github.com/kamui1999/Images/blob/main/Captura%20de%20pantalla%202025-01-11%20134726.png)

Then we must press **"F3"** And select the option **"Transfer Mesh Data"** And then **"Colors"**

![](https://github.com/kamui1999/Images/blob/main/Captura%20de%20pantalla%202025-01-11%20131354.png)

![](https://github.com/kamui1999/Images/blob/main/Captura%20de%20pantalla%202025-01-11%20131403.png)

And with this we should have set our vanilla Hair with all the properties needed to work.



