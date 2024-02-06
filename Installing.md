## Tags (IMPORTANT)
When you import the unity package, some of the tags may be in the wrong order - please see below the order they should be in.
![Alt text](image.png)
If they are not in order, **THINGS WILL NOT WORK**, and you will need to remove and readd them.

## Mod Loader
1. You should see a prefab `Descenders Split Timer > Mod Loader > Mod Loader.prefab`, put this into your unity scene.
2. Save and export.
3. Paste `ModLoaderInstaller.bin` from [the main release](https://github.com/nohumanman/descenders-modkit/releases/tag/main-release) into the same folder as your mod (that is, **the same folder where** the `Windows` directory and `.info` file and `[modname]-Assembly-CSharp.dll` are), .

You should be able to load up the map and have the bike switcher and stats mod working. **You will need to repeat the `ModLoaderInstaller.bin` step every time you export, as the exporter will overwrite this file**.



## Teleport Pad
