A prefab used to display tooltips with various contents.

# Importing the prefab
1. Download the prefab and export as a unitypackage.
2. Open the project you want to import to.
3. Right click in the project panel and select "Import Packages" -> "Custom Package"
4. Select the TooltipPrefab.unitypackage file.
5. You should now have a folder named "Tooltips", with a few subfolders.
6. In the "Prefabs"-folder, drag the SimpleToolTip prefab onto the object in the hierarchy you want to have a tooltip.
7. Select the "CenterEyeAnchor" in the scene tab as the Canvas Event Camera.
8. Drag the XR Rig from your scene to the Player variable of the Tooltip Script component.
9. Drag the TooltipManager Prefab into your scene.

# Using the tooltips from the editor (static tooltips)
1. Edit the header and text content fields.
2. Optionally adjust the display conditions of the tooltip.

# Using the tooltips through scripts (dynamic tooltips)
1. Get a reference to the tooltip. This is usually done through `TooltipScript tooltip = ObjectWithTooltip.Find("SimpleToolTip");`
2. To activate the tooltip, use `tooltip.Activate()`. Note that unless it is disabled in the tooltip manager, this will also close all other tooltips.
3. To disable a tooltip, use `tooltip.Deactivate()`.
4. To alter the contents of a tooltip, assign a string value to the header or text content. Examples: `tooltip.TextContent = "New Tooltip Content"` `tooltip.Header = "New Tooltip Header"`.
5. Any alterations to content, position, or activation status will update dynamically while running.

# Creating tooltips during runtime
1. Get a reference to the Tooltip Manager
2. Call the InstantiateTooltip function of the Tooltip Manager
3. The InstantiateTooltip function uses the following parameters:
 - `Transform Parent` | A reference to the transform that the tooltip is attached to.
 - `string Header` | The header of the tooltip.
 - `string Content` | The content of the tooltip.
 - `string StartState` | The starting state of the tooltip. Allows "Open", "Closed", and "Minimized". Optional, defaults to "Open".
 - `bool RemoveHeader` | Whether the header should be visible or not. Optional, defaults to false.
 - `bool Unclosable` | Whether the tooltip should be impossible to close. Optional, defaults to false.
 - `bool FacePlayer` | Whether the tooltip should face the player. Optional, defaults to true.
 - `bool AlwaysAboveParent` | Whether the tooltip should always be above the parent object (Keep world x and z location of parent, and have y be a fixed distance above. Optional, defaults to true.
 - `bool CloseWhenDistant` | Whether the tooltip should close when player is too far away, as determined by CloseThreshold. Optional, defaults to false.
 - `float CloseThreshold` | How far away the player has to be for CloseWhenDistant to take effect. Optional, defaults to 10f.
4. An example can be found in the script `TestScript.cs`, which creates a minimized tooltip whenever space is pressed.

# Tooltip Properties
- **Player**
 - A reference to the transform of the XR Rig. Will automatically apply the first transform with the Player tag. During runtime it references the HMD, as the rig itself does not move with the player.
- **Starting State**
 - Whether the tooltip should be inactive, minimized (only shows header), or expanded (shows both header and text content).
- **Face Player**
 - Whether the tooltip should face a static direction, or be readable from all angles by rotating to face the player always.
- **Always Above Parent**
 - Determines if the tooltip should always be above the object it is attached to in the world Y-axis, or if it should rotate with the object (if the object is turned upside down, the tooltip will be upside down below the object)
- **Close When Distant**
 - Whether the tooltip should deactivate itself if the player is too far away from it. Distance is dependent of *Close Threshold*
- **Close Threshold**
 - The number of units before the tooltip automatically closes if *Close When Distant* is enabled. If *Close When Distant* is disabled, this does nothing.
- **Header**
 - The text displayed in the header of the tooltip (blue section). Is visible both while the tooltip is expanded and minimized.
- **Text Content**
 - The text displayed in the content section of the tooltip (white section). Is visible only when the tooltip is expanded.
- **Activation Event**
 - Used during runtime by the Tooltip Manager.

*Note: The Header and Text Content will not update while in the editor, only during runtime. This is a technical limitation caused by simplifying the process of editing those variables.*