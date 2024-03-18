# UV0 / Shaded Hair

UV0 is the shaded part of Hairs, examples of this would be here:

![image](https://github.com/Raytwo/Cobalt/assets/149892592/fe004bfc-efad-4c7a-bada-c99cf0b5c83b)
![image](https://github.com/Raytwo/Cobalt/assets/149892592/7612db17-d6a9-44f6-88f7-0e2fbb05e2f4)

Hairs in Fire Emblem Engage do not have textures, instead the materials give the hair colors in the assettable, with some exceptions like Alear's hair.
UV0 is what shows the game what's the darker hair colors and what's the normal colors. Here's an example with a custom model edited to fit how this works.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/8caff165-3304-4ae1-a646-3d39588fa5d2)
![image](https://github.com/Raytwo/Cobalt/assets/149892592/d247f27e-5477-4a8f-89d2-7ce3c439d854)

The texture used is not going to be used in the game, it's just to see how it can look. A 500x500 image that's 2 different colors on top and bottom will be good, here's one you can use to edit to see what the final hair might look like. Just make sure to remove it in blender from mtHair
The example pictures don't look as good in game, always look at other hairs to compare since the UV0 is sharper and smaller and jagged. Start by shading the parts that will obviously be shaded, such as the underneath the hair strands, find small openings and work from there.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/4e6b6b25-3193-4f2b-9028-3a9ca0446b62)

![hair UV0](https://github.com/Raytwo/Cobalt/assets/149892592/c94dd19b-a00d-4007-97bd-3a3c71792a63)

When you are UV Mapping UV0, the model you use might not actually be detailed enough to replicate how the Engage hairs look. You can either choose to edit it, but if you want to preserve the model, you should just shade the parts of the hair that will obviously be shaded, like underneath the hair, or underneath and/or around the bangs or strands.
Be careful if you make any mesh edits at all, when you make your mesh edits you should import the FBX to unity regardless of if its ready or not to check tangents/normals.

# UV1 / Angel Ring

https://www.youtube.com/watch?v=OefqnUZFdt4
Sometimes it might be better this way to UV map the angel ring than to do it by hand if the mesh has low detail.


## Visualizing where to put the angel ring

If you've seen the other edit please forget about it this is a better way.
The way Engage Hair angel rings are placed correlate to the hair, this can be an easy way to deduce where to put them.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/682eeee3-4012-4976-9684-b1ae3103112d)

Please take a look at the alignment of the circles and how It works with yunaka's hair. see how they get bigger as the hair goes down?
Note that Yunaka has long hair, and someone Male alear only has 2 because he has short hair. notice how the circles get bigger as they go down her hair which is getting wider?
If you can't understand, only look at how the dotted line correlates to the Angel Ring. The Green sphere is there because without it, we wouldn't know where to put the dotted line.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/f9e0aca1-1f17-4fff-a2cd-1c2b438b3ff4)



![image](https://github.com/Raytwo/Cobalt/assets/149892592/260654c5-750f-4e37-b588-add53e59ea5d)

now, for your hair use this picture to help you understand where to put the angle rings
Use this as a guide, and remember that it should be up to you whether it looks right or not, since stuff like this is on a character-by-character basis, theres no "rule" for how much angel rings they have


# Vertex Colors
I will use blender to show how fire emblem engage uses vertex colors for gradients on hair.
Red is for outlines, you should Ctrl K the whole mesh with this red before applying any vertex colors.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/f5775f3b-9dce-4c53-a300-0b08ee2f2e92)

Green is for darker hair gradients, look in this picture how Madeline's hair bangs from top to bottom go from pale blonde, to dark yellow.

![image](https://github.com/Raytwo/Cobalt/assets/149892592/04e2d0cd-452a-469a-ae52-f96a6231fc83)

![image](https://github.com/Raytwo/Cobalt/assets/149892592/a67fca86-a588-49f0-a7be-fa40f9ee29f0)

Blue is for engage hair gradients
A good example of seeing how blue effects gradient's is engage+ hair color 

![image](https://github.com/Raytwo/Cobalt/assets/149892592/f26a870e-6044-4853-bb25-f731a45896a6)

the pinkish red is caused by the blue. 

![image](https://github.com/Raytwo/Cobalt/assets/149892592/d88af0de-2024-4126-940d-8c12bdc7478d)

MORE COLORS
to use a gradient that will do what green and blue will do, simply use this color

![image](https://github.com/Raytwo/Cobalt/assets/149892592/baf1a30d-4838-4dbe-b4b9-0a81a3597688)

Ctrl K the mesh to red, then mix green and blue, or use green and blue separately, to get the looks you want.
If this still doesn't make sense, check out the pictures below for an official example.
The left is Madeline's Hair, and the right is Marni's hair

![image](https://github.com/Raytwo/Cobalt/assets/149892592/8198b5cd-cdd7-4110-9658-d9940ffbf2f6)

Madeline is a playable unit who can engage, while Marni isn't. The hairs look exactly the same in game, except with the added engage colors. Now can you see how the colors interact between each one now that the possibility of engaging is included in this hair, and how they mix?