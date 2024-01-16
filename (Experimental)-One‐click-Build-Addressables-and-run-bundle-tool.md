This is for those of you familiar with the `Build Addressables` then `bundle_tools fix` loop when working on custom bundles.

This package will replace the flow where we 
- Build the addressables
- Switch to cmd to run bundle_tools fix
- Select the settings.json file

Instead, you will only need to click one "build" button.

## How to use

1. Download the package [here](https://github.com/DivineDragonFanClub/pyra-costume/raw/6278644c2c568be032347e7c1b2a9e1adff41ffe/Resources/unity%20packages/Autobuild_v1.unitypackage).
2. Install it into your Unity project.
3. You should see a new menu called `Divine Dragon`. Open the `Divine Dragon Window`
<img width="171" alt="image" src="https://github.com/Raytwo/Cobalt/assets/3914917/a566bcf7-655e-4d6f-9da2-62891c6f5c55">

4. You should see this 
<img width="665" alt="image" src="https://github.com/Raytwo/Cobalt/assets/3914917/a86c45e5-9a88-43c7-a637-e540c5aadb37">

5. Either by inputting the text directly, or using the `Browse for output path` button, set the output path for where you want your bundles to go. This is equivalent to the path you pass into `bundle fix` when calling it manually. You can use `Open output path` to confirm you have inputted it correctly.
6. Click the `Build Addressables and Patch Bundles` button.
7. After that finishes, check the Unity console. If you don't see any errors, hopefully everything worked!




