# Scripting in Unity
This section refers to any scripting done and beign exported through Unity and the ModTool mod exporter, and hence is subject to restrictions and bugs that are explained here.
## Restrictions
### Using MonoBehaviour
- You are not able to use scripts that inherit from MonoBehaviour. 
- If your project contains any scripts that inherit from MonoBehaviour, it will refuse to export.
- It is possible to remove these restrictions to allow the ModTool to export, but it will infinitely unpack unpon opening.
## Key Items
Some of these are also described in the [Descenders Modding Guide](https://mod.io/g/descenders/r/descenders-modding-guide).
### `Player_Human`
- This is the name of the player you play as.
- There should always be only one of these.
- This object is created after the Start() function is called.
- You can do fun stuff with this like `GameObject.Find("Player_Human").transform.localScale = new Vector3(1, 1, 1) * 20`
### `Networked_Human`
- This is the name of all other players
- There are multiple occurences of this gameobject with the same name (each representing a different networked player)
### `State_ReplayBrowser`
- This is a gameobject that is enabled in the scene when the player is currently in replay mode
- This can be detected and used to stop certain scripts when in replay mode
### Pause Menu Detection
- `UI_Pause`, `UI_Options`, `UI_OptionsGameplay`, `UI_OptionsVideo`, `UI_OptionsAudio`, `UI_OptionsKeyBindings`, `UI_OptionsLanguages` - Each of these gameobjects represents a particular section of the UI menu
- When one of these gameobjects is active, the user is in the pause menu
### Getting the Player's Team
incomplete
### Stopping the player
`PlayerHuman.SendMessage("SetVelocity", Vector3.zero);`
### Snapping the Camera
incomplete
### Bail the player
There is a public function on `Player_Human`, `Bail()`.
Call this function with `GameObject.Find("Player_Human").SendMessage("Bail()")`
## Example
```
using System.Collections;
using ModTool.Interface; // we must import ModTool.Interface so that we can use ModBehaviour.

public class YourClass : ModBehaviour // inherit from ModBehaviour instead of MonoBehaviour
{
    public void Update(){
        // keep bailing the player
        GameObject.Find("Player_Human").SendMessage("Bail()");
    }
}
```
This script should be attached to a gameobject and you're dandy.

## Reloading assemblies

When you load a mod in descenders, it loads the assemblies for it. These assemblies are never unloaded, as such, they are cached in the game. This means that if you update code in a unity project and re-export using the same version number, the game will load the previously cached assembly.

# Scripting outside of Unity
