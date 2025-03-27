### Phasing through gameobjects
1. Click on the gameobject you phase through (Note: if there is no "Mesh Filter" component on this gameobject, then you need to click on one of the children of this gameobject until you find the one(s) with the "Mesh Filter" component)
1. Scroll to the bottom of the **Inspector menu**
1. Click Add Component
1. Search "Mesh Collider" and click on Mesh Collider
1. The "Mesh" field of the "Mesh Collider" should be the same as that on the "Mesh Filter", if not, change it

### Loads of yellow warnings
Yellow warnings are fine, you can export with them. They might cause slight performance issues but your game will run. If you have red errors they will need to be resolved in order to export.

### I keep glitching into the terrain in Unity
click on the terrain and then click `f` - that should fix it.

### When I load up my map I load into a completely different map / falling through sky
Chances are you've got multiple scenes in your project. Descenders likes only one Scene.
1. Go to your Project Tab in Unity, find the search bar (the bar with the magnifying glass)
1. Press "Scene" (this will show all of the scenes in your Project)
1. Delete the Scene(s) you are not using 

Note: there is a small chance this is caused by a long scene name, but this is unconfirmed.

### Map is infinitely unpacking
There are a number of reasons this could happen
- Special characters - no special characters are allowed in the mod name, descripion, or version number. This includes characters like `.`, `=`, `-`.
- Extra scenes - see 'When I load up my map I load into a completely different map'
- Incompatible assets - make a backup and remove assets slowly until export works
- Incompatible scripts - see 'incompatible scripts'
- Corrupt ModTool - reimport the ModTool (or all assets at Assets>Reimport all)

### I have red errors / incompatible scripts
__If no scripts are important (you're not using any)__
1. In your **Project Tab** in Unity, click the "search by type" icon

![image](https://github.com/nohumanman/descenders-modkit/assets/66914478/cfbb5472-0038-4d14-a8a4-3193582bfe05)

2. Press "Script" (this will show all of the scripts in your Project)

![image](https://github.com/nohumanman/descenders-modkit/assets/66914478/2639150a-1f85-4202-b2ad-6e2ebe298f5f)

3. **Delete *all* scripts that have the C# symbol on them** (do not delete them if they have nondescript text - those are important for the Mod Exporter)

![image](https://github.com/nohumanman/descenders-modkit/assets/66914478/e92326a6-195f-4cc6-8e7e-c20346d1d5b1)

__If these scripts are important__
- Double click on the script in the project tab in Unity
- paste "using ModTool.Interface;" at the very top of the script
- Find the text in the script that says "MonoBehaviour"
- Change this text to "ModBehaviour"

### Camera is high above the rider but still moves?
Items in your scene may be below y=0 (i.e. negative). Press CTRL-A and move all objects above y=0.

### Startline isn't working properly?
- Reimport the ModTool package

### When I load up the map, it says unauthorized modifications detected!
- This usually happens when a game is pirated.
- This can also occur when you play the game in offline mode, or occasionally when launching from a desktop shortcut instead of the steam app.
- This can also occur if your name is "descender", "goldberg", "skidrow", or "player", you must change your name as these names are associated with common priated game distros.

### I'm fall through the map when I join
1. Check if you have multiple scenes. If you have the Modkit in Unity, you can do `Tools > ModTool > Proper Verify` to check this.
2. Check if your gameobjects have mesh colliders on them - if they don't, you're player will go through them. Refer to a [descenders mapping guide](https://mod.io/g/descenders/r/descenders-modding-guide) or unity tutorial if you don't know how to do this.
3. This can also be caused by the same issues as when the [map is infinitely unpacking](#map-is-infinitely-unpacking), so follow further steps there.

__If you don't know what these scripts are and don't think they're important__
- In your Project Tab in Unity, find the search bar (the bar with the magnifying glass)
- Click on the button immediately to the right of this
- Press "Script" (this will show all of the scripts in your Project)
- Delete all scripts that have the C# symbol on them (do not delete them if they have nondescript text - those are important for the Mod Exporter)

### Where do I find my output log?
Your output log can be found in the folder:
```
%appdata%/../LocalLow/RageSquid/Descenders
```
as `output_log.txt`