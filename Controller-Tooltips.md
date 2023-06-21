###### Subcomponent of the Tutorial

## Controller Tooltips
##### Tooltips to introduce the controllers to new users

### Initial Setup
1. Drag the ControllerTooltips prefab from the tutorial/prefab folder into your hierarchy.
2. Adjust eventual parameters in the editor.

### Usage
The controller models will automatically detect the position of the hands and swap themselves out for the current models based on client device.

To activate the controllers with all tooltips, call `EnableTTController();`.
To deactivate the controllers, call `DisableTTController();`.

To activate the controllers with specific tooltips, call `SetActiveControllerTT(List<String>-parameter);`, where List<String>-parameter is a list with any selection of the following strings: `"Grip"`, `"Trigger"`, and `"Thumbstick"`.
The same function is used to edit which tooltips are active, by calling it with a list of the new tooltips that should be active (A list excluding any tooltips that shouldn't appear).