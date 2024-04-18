
# Adding Prefab & Setting values
- Drag the prefab to your scene from VR4VET/Components/PauseMenu/Prefabs/VR4VER-PauseMenu
- To open the menu, assign the function NewMenuManger.PressHoldMenu to an input. Follow the first and last step of the [VR4VET Input Actions](VR4VET-Input-Actions) wiki page to do this.
  - The input for the menu is now configured to open from the X button on the left controller and the 0 button on the keyboard.
  - The MainMenuTest.unity scene contains an example of the menu configured.

## Menu Layers 
This is the only field that you **need** to assign.
These are the layers that will be rendered while you are in pause mode, excluding the other layers.

![image](https://github.com/vr4vet/vr4vet/assets/8094167/4dec79f1-5361-4a1a-9eb5-6f21194ed03f)


## Optional values
1. Pause Skybox Mat: Skybox to switch when going into Pause
2. Skybox Mat: Skybox to switch when going out of the Pause-Menu
3. Walls Material: When Paused, this material becomes transparent, it won't work is the Material is set to Opaque or if it is part of an Fbx
4. Hold to Open: If true, you need to hold the input key to open the Menu \
![image](https://github.com/vr4vet/vr4vet/assets/8094167/302809c2-2913-4e41-a2bc-ce0fcf22aded)




## Canvases 
The Pause-Menu Contains 3 Canvases, all of them having the *Canvas Follow* Script: [Canvas Follow](canvas-follow)
1. MainCanvas
2. AboutCanvas
3. ControlCanvas


