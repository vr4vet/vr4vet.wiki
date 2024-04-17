# How to add extra inputs

## Add an empty object with Player Input component to scene
![image](https://github.com/vr4vet/vr4vet/assets/69513958/feff21d8-e0ac-46cc-84f8-4f15e3e5dd65)
* **Actions**: Set in VR4VET Input Actions.inputactions here
* **Behavior**: Select Invoke Unity Events

## Add an action in VR4VET Input Actions
![image](https://github.com/vr4vet/vr4vet/assets/69513958/a84637a0-d5af-4eb8-812d-8637a43f8346)
* **Action Type**: Select Button here

## Configure a binding in action
![Screenshot (2)](https://github.com/vr4vet/vr4vet/assets/69513958/96dd7477-bcf1-4b40-b64c-b107c53f5bb1)
* **Path**: Select XR Controller > XR Controller (LeftHand) or XR Controller (RightHand) > Optional Controls > Then select the control you want. PrimaryButton represents the press of the X/A button on the Oculus. Follow this page https://docs.unity3d.com/Manual/xr_input.html to choose the right control for your input.

## Create a function with InputAction.CallbackContext as parameter
![image](https://github.com/vr4vet/vr4vet/assets/69513958/5e4a3eb7-da7f-4e0d-ba93-84ae965dc9ef)
* Create the function that will be triggered by the input. Use context.performed to execute code when the input has been performed.

## Add the previous function to the Player Input component in scene
![image](https://github.com/vr4vet/vr4vet/assets/69513958/36e44f3b-7656-43ad-a9f9-88b9d85c2084)
* In the Player Input component, under Events and Default, add the function under the corresponding action. For the main menu, the action was called Menu.

This example can be viewed in the MainMenuTest.unity scene. \
More information about the input system can be read about here: https://docs.unity3d.com/Packages/com.unity.inputsystem@1.5/manual/Actions.html#action-callbacks

