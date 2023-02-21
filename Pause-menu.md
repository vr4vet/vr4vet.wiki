
# Adding Prefab & Setting values
- Drag the prefab to your scene from VR4VET/Components/PauseMenu/Prefabs
- If you wish you open the menu you just need to assign NewMenuManger.PressHold to an input.

## Assigning values 
There are 2 Fields you **need** to make sure are added to the menu
1. Player: The Player object so the menu can position itself correctly 
2. Menu Layers: the layers that will be rendered while you are in pause mode
![image](https://user-images.githubusercontent.com/8094167/220327259-81ad852c-15c8-4511-a530-32c22a8e6cf9.png)

## Optional values
1. Pause Skybox Mat: Skybox to switch when going into Pause
2. Skybox Mat: Skybox to switch when going out of the Pause-Menu
3. Hold to Open: If true you need to hold the input key to open the Menu

![image](https://user-images.githubusercontent.com/8094167/220328503-9d70ebe4-ab96-4c84-9b30-ee5186299533.png)

## Canvases 
The Pause-Menu Contains 3 Canvases, all of them having the *Canvas Follow* Script: https://github.com/vr4vet/vr4vet/wiki/Canvas-follow-script
1. MainCanvas
2. AboutCanvas
3. ControlCanvas


