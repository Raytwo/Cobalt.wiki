# Setup
This springbone guide assumes that you have already [set up a Unity Project](https://github.com/Raytwo/Cobalt/wiki/Setting-up-your-Unity-project) for custom model bundles. Additionally you should familiarize yourself with setting up custom bundles before attempting to incorporate springbones into your models.
This guide will not cover how to set up collisions on a model.
## Adding Springbone Libraries in your Unity Project
Firstly, ensure that any existing Springbone assemblies are removed from your project i.e. any dlls or script assets relating to springbones, spring job manager, editor visualization, etc.
After the project is cleared download the latest version of the spring bone asset pack - [Unity Chan Spring Bone Package Version 3 - 10/02/23](https://discord.com/channels/608790115002875934/1078157305918537758/1158339682195755049)
Install the package either by double clicking it with your project open or by navigating to Assets/Import Package/Custom Package
![image](https://github.com/Raytwo/Cobalt/assets/146791546/4f0d6ff9-772a-47ca-97ae-4583c58d561e)
After installing all of the components for the package verify that the scripts compiled correctly by checking the console. In case of any errors in the console there may be some remaining assets from a previous springbone installation
You should have a UTJ tab available in the unity editor to open the spring bone window - it's useful to dock this window for easy access.
![image](https://github.com/Raytwo/Cobalt/assets/146791546/ab6e6aad-40de-4e43-bfcc-7f1ca6a24f50)
## Model Prep
Before setting up spring bones in Unity you should ensure that your model is set up correctly for the spring bones to behave normally.
IF you are not using bones from a vanilla FEE model there's a good chance you will need to make some adjustments.
This guide will be using Blender 3.5.1 for this step.
### Checking bone axes
First you should enable bone axes display under the viewport settings of your model's armature

![image](https://github.com/Raytwo/Cobalt/assets/146791546/966ea047-36e3-4506-a478-8a43d5424b80)

Make sure that the chain of bones you want to act as a spring bone has consistent bone axes otherwise the spring bone may behave erratically.
If your bone chain has misaligned axes like the below image you can correct them either by copying the roll value from the parent bone down to the children or by recalculating the roll.
![image](https://github.com/Raytwo/Cobalt/assets/146791546/b003d5f0-2db6-48fc-9b34-5c28b1593c1b)

To recalculate the bone roll select all of the bones in the chain and navigate to option in the menu or hit Shift + N
![image](https://github.com/Raytwo/Cobalt/assets/146791546/89328c0f-45b2-43bc-8839-4bdf5bb3bb87)
After recalculation:

![image](https://github.com/Raytwo/Cobalt/assets/146791546/3ab9c807-4b95-456e-9220-d0b72b2d6597)
### Adding end bones
Unity uses the children of a node for various springbone calculations, so you should add an end bone to the end of any springbone chain to avoid errors
You can add a child bone simply by selecting the tail of the last bone in the chain and extruding with the E key

![image](https://github.com/Raytwo/Cobalt/assets/146791546/b08c5895-a376-4b20-a678-dfd3a2bdae19)

![image](https://github.com/Raytwo/Cobalt/assets/146791546/b488770b-1ab0-4fd1-aa89-724f0f2962a6)

You can align the axis of the newly extruded bone and rename it to indicate it is an end bone
# Adding Spring Bones to your model in Unity
Springbones are added as script components on the transform nodes of a prefab and can be added from the inspector using the add component button

![image](https://github.com/Raytwo/Cobalt/assets/146791546/6ccca5db-4b81-4af5-a208-cfd893470fd7)

![image](https://github.com/Raytwo/Cobalt/assets/146791546/94544759-c5aa-4bca-be9c-024a4e79db6f)

![image](https://github.com/Raytwo/Cobalt/assets/146791546/7f78055a-0555-425e-9d3e-21e16480f26b)

For a chain of springbones each node will need a springbone component added.
You can select all of the nodes you want to add springbones to so that you can add the springbone component to all of the nodes at one time

![image](https://github.com/Raytwo/Cobalt/assets/146791546/ef897148-a1ad-4028-a4b9-b74abf605cc8)

In addition to the springbone components a group of springbones needs a springbone job manager component added on a parent node

![image](https://github.com/Raytwo/Cobalt/assets/146791546/27150b85-c8cb-4337-bf0c-eaec7b54ff99)

![image](https://github.com/Raytwo/Cobalt/assets/146791546/1817a8fb-a30b-49b7-9456-050a7776bb7c)

## Configuring springbone properties
For a springbone component the properties can be configured to control the behavior of the springbone. It's important to configure these values to prevent clipping and ensure the bone moves smoothly

The primary properties of a springbone are the force values and angle limits

![image](https://github.com/Raytwo/Cobalt/assets/146791546/71b56698-fd33-4b6c-8c70-e0757117ed04)

### Force Attributes
To configure force attributes correctly it's important to understand what each value affects in the springbone's behavior

**Stiffness** - Stiffness controls how resistant the springbone is to motion. A higher stiffness value is appropriate for springbones that shouldn't move much and the first bone in a springbone chain.
A high stiffness value that will result in very little movement is 100
A low stiffness value that will not resist movement is 0.1
For a chain of bones you can iteratively decrease the stiffness by half of the prior value to achieve a chain of bones that is moves smoothly without being too stiff throughout or too loose at the root bone

**Drag** - Drag controls how the springbone is affected by air resistance. A bone with high drag will get pulled back as a character moves forward while a bone with low drag will not. You should keep drag force low on any bones that are on the front of the character model so that they will not get dragged back into the character's body. Inversely, a high drag value can be used for bones behind a character that should flow along with their movement from behind them.
A drag value of 0.1 or lower is best for springbones in front of a character
A drag value between 0.1 and 1 can be used elsewhere
it's best to keep drag at a consistent across a chain of springbones

**Spring Force** - The spring force setting doesn't appear to affect springbone behavior in any meaningful way. It is set to Y -0.0001 all vanilla springbones I have checked, so that's a safe value to use

**Wind Influence** - This value is self-explanatory, it affects the influence that wind forces have on a spring bone. If the spring bone represents a something heavy that shouldn't blow in the wind a low value or 0 should be used

### Angle Limits

**Angle Limits** - Angle limits dictate how far a spring bone can rotate in relation to the pivot bone for both Y and Z axes. Limits need to be enabled and assigned min and max rotation values. To visualize the limits you should select the pivot node for the respective springbone and look at the axes of that node

![image](https://github.com/Raytwo/Cobalt/assets/146791546/cdc78276-142b-43c8-9c15-60aa5e2bdb00)

You can confirm the rotation axes by checking the rotation gizmo for your pivot node. you can change to a rotation gizmo with the E or Y key in Unity

while facing an axis directly clockwise rotation is positive and counterclockwise is negative

![image](https://github.com/Raytwo/Cobalt/assets/146791546/7c63abcd-85d2-4e39-8683-50232c45efe1)

So in this example the Y axis rotates the skirt bone down with positive values and up with negative values, so angle limits can be set accordingly to prevent much rotation on Y axis positive so that the skirt won't clip into the legs

### Other Properties

**Pivot Node** - A separate transform node must be assigned to this property so that the spring bone will rotate correctly. You can create pivot nodes using the Spring Bone Window, which has a create pivot button

This button will create a pivot node for the selected bone

![image](https://github.com/Raytwo/Cobalt/assets/146791546/3661850b-ba0e-40a4-9ac1-3839f1f0641b)

After the pivot is created you can drag and drop it to the Pivot Node property from the hierarchy view

![image](https://github.com/Raytwo/Cobalt/assets/146791546/b1dc4dc7-5ca5-48e4-a7ae-d0b2dffc48d0)

**Collision Radius** - Collision radius determines the size of the collision node for a spring bone. Even if colliders are not created a bone can still collide with the ground, so this value needs to be set. 0.05 is a good radius for a reasonable collision sphere.

**Enable** - This checkbox doesn't seem to affect any springbone behavior. Even if it is unchecked a springbone will still function

# Adding Spring Job Managers

**WIP**