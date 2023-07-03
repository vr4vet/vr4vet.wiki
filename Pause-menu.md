
# Adding Prefab & Setting values
- Drag the prefab to your scene from VR4VET/Components/PauseMenu/Prefabs
- If you wish you open the menu you just need to assign NewMenuManger.PressHold to an input.

## Assigning values 
There are 2 Fields you **need** to make sure are added to the menu
1. Player: The Player object so the menu can position itself correctly 
2. Menu Layers: the layers that will be rendered while you are in pause mode
![image](https://github.com/vr4vet/vr4vet/assets/8094167/4dec79f1-5361-4a1a-9eb5-6f21194ed03f)
![image](https://user-images.githubusercontent.com/8094167/220340423-d08d8804-7568-4173-a658-459fd12ae5b5.png)

## Optional values
1. Pause Skybox Mat: Skybox to switch when going into Pause
2. Skybox Mat: Skybox to switch when going out of the Pause-Menu
3. Walls Material: When Paused, this material becomes transparent, it won't work is the Material is set to Opaque or if it is part of an Fbx
4. Hold to Open: If true you need to hold the input key to open the Menu
![image](https://user-images.githubusercontent.com/8094167/220340341-17c4aa72-a7cc-4158-9243-6dfd9a4830c9.png)



## Canvases 
The Pause-Menu Contains 3 Canvases, all of them having the *Canvas Follow* Script: https://github.com/vr4vet/vr4vet/wiki/Canvas-follow-script
1. MainCanvas
2. AboutCanvas
3. ControlCanvas


