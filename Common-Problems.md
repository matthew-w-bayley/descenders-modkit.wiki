### Phasing through gameobjects
1. Click on the gameobject you phase through (Note: if there is no "Mesh Filter" component on this gameobject, then you need to click on one of the children of this gameobject until you find the one(s) with the "Mesh Filter" component)
1. Scroll to the bottom of the **Inspector menu**
1. Click Add Component
1. Search "Mesh Collider" and click on Mesh Collider
1. The "Mesh" field of the "Mesh Collider" should be the same as that on the "Mesh Filter", if not, change it

### What unity version is this?
Unity 2017.9.4f1

### What do I need to export?
Most of the time, you need `Scenes` and `Code` enabled in the content on your mod exporter menu. **There is no situation in which you need to export Assets**, it will just increase the size of your mod for no reason.

### Loads of yellow warnings
Yellow warnings are fine, you can export with them. They might cause slight performance issues but your game will run. If you have red errors they will need to be resolved in order to export.

### I keep glitching into the terrain in Unity
click on the terrain and then click `f` - that should fix it.

### When I load up my map I load into a completely different map?
Chances are you've got multiple scenes in your project. Descenders likes only one Scene.
1. Go to your Project Tab in Unity, find the search bar (the bar with the magnifying glass)
1. Press "Scene" (this will show all of the scenes in your Project)
1. Delete the Scene(s) you are not using 

### What font does Descenders use?
[Share Tech Mono Regular](https://fonts.google.com/specimen/Share+Tech+Mono)

### I have red errors / incompatible scripts
__If these scripts are important__
- Double click on the script in the project tab in Unity
- paste "using ModTool.Interface;" at the very top of the script
- Find the text in the script that says "MonoBehaviour"
- Change this text to "ModBehaviour"

__If you don't know what these scripts are and don't think they're important__
- In your Project Tab in Unity, find the search bar (the bar with the magnifying glass)
- Click on the button immediately to the right of this
- Press "Script" (this will show all of the scripts in your Project)
- Delete all scripts that have the C# symbol on them (do not delete them if they have nondescript text - those are important for the Mod Exporter)