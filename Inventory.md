# Importing inventory package
After importing the latest release of the inventory package, the prefab should appear under VR4VET/Components/Inventory/Prefabs/PopupInventoryAnchor
along with all necessary dependencies

## Adding the prefab to the XR Rig
In order for the anchor to be placed properly on the rig's left hand, the prefab needs to be attached to the left-hand controller  
`XR Rig Advanced > PlayerController > CameraRig > TrackingSpace > LeftHandAnchor > LeftControllerAnchor > LeftController > PopupInventoryAnchor`

## Adjusting the keybind
Under Assets/BNG Framework/Input there is a list of inputs that come bundled with the BNG framework  
![inputs](https://github.com/vr4vet/vr4vet/assets/56634061/5278a7a5-f8c8-48b7-8ab1-99ad414e1019)
  
Double-clicking any of the inputs brings you to this window where you can customize the mappings for these inputs  
The selected input `Slow Time` is used by the inventory prefab since it was not mapped to anything else (currently)
![mappings](https://github.com/vr4vet/vr4vet/assets/56634061/569ce5cb-38e3-48a4-b061-bbf0b3e50f7b)  

Use the `Path` option under Binding to select the appropriate mapping on the controller to correspond to that input  
The `secondaryButton [LeftHand XR Controller]` corresponds to the 'Y' button and it is used by the inventory prefab by default  
**!Note!:** Make sure that 'Generic XR Controller' is selected when adding a binding  

You can then use the input from the BNG Framework and add it to the inventory prefab  
under `Input Action` to be used to open and close the popup  
![Untitled](https://github.com/vr4vet/vr4vet/assets/56634061/881a2a22-6092-4680-9813-75d64507271c)  

