
# Adding Prefab & Setting values
- Drag the prefab to your scene from VR4VET/Components/PauseMenu/Prefabs
- If you wish you open the menu, you just need to assign NewMenuManger.PressHoldMenu to an input.
Note: you should use this method for both long press and short press inputs

## Menu Layers 
This is the only field that you **need** to assign.
These are the layers that will be rendered while you are in pause mode, excluding the other layers.

![image](https://github.com/vr4vet/vr4vet/assets/8094167/4dec79f1-5361-4a1a-9eb5-6f21194ed03f)


## Optional values
1. Pause Skybox Mat: Skybox to switch when going into Pause
2. Skybox Mat: Skybox to switch when going out of the Pause-Menu
3. Walls Material: When Paused, this material becomes transparent, it won't work is the Material is set to Opaque or if it is part of an Fbx
4. Hold to Open: If true, you need to hold the input key to open the Menu
![image](https://user-images.githubusercontent.com/8094167/220340341-17c4aa72-a7cc-4158-9243-6dfd9a4830c9.png)
![image](https://github.com/vr4vet/vr4vet/assets/8094167/302809c2-2913-4e41-a2bc-ce0fcf22aded)




## Canvases 
The Pause-Menu Contains 3 Canvases, all of them having the *Canvas Follow* Script: https://github.com/vr4vet/vr4vet/wiki/Canvas-follow-script
1. MainCanvas
2. AboutCanvas
3. ControlCanvas


