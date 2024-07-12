## Unity 2017.4.9f1
For descenders modding [you must use Unity 2017.4.9f1](https://github.com/nohumanman/descenders-modkit/wiki/FAQ#can-i-use-a-unity-version-other-than-unity-2017), Unity have removed the 2017.4.9f1 installs from the archive on their website. To install Unity 2017.4.9f1:
1. Download and install the [Unity Hub](https://unity.com/download)
2. Click 'install' on https://unity.com/releases/editor/whats-new/2017.4.9, this will open Unity Hub and show download options.

## Mod Loader
1. You should see a prefab `Descenders Split Timer > Mod Loader > Mod Loader.prefab`, put this into your unity scene.
2. Save and export.
3. Paste `ModLoaderInstaller.bin` from [the latest release](https://github.com/nohumanman/descenders-modkit/releases) into the same folder as your mod (that is, **the same folder where** the `Windows` directory and `.info` file and `[modname]-Assembly-CSharp.dll` are), .

You should be able to load up the map and have the bike switcher and stats mod working. **You will need to repeat the `ModLoaderInstaller.bin` step every time you export, as the exporter will overwrite this file**.

## Tags
When you import the unity package, some of the tags may be in the wrong order - please see below the order they should be in.
![Alt text](image.png)
If they are not in order, **THINGS WILL NOT WORK**, and you will need to remove and readd them.

## Teleport Pad
