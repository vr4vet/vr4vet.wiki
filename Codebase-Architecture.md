Note: All the VR4VET specific content can be found in `Assets/VR4VET/*`, anything else is either a library, plugin or an example for such things.

# Contributing
When contributing, either by adding features as discussed and stated in one of the Milestones, or fixing an issue, one would have to make a pull request and wait for it to be reviewed either by someone who has already worked on the same feature or topic, or just someone who can merge it. Usually each contributing university has someone who can merge pull requests.
It is best to leave a PR open for atleast a few hours if not a day before merging, unless it is a very small change (like slightly moving an object or changing a variable in the inspector.).


# Proprietary Software
BNG (Bearded Ninja Games) Framework is proprietary software and thus cannot be stored on the online repository, you will need to put your own copy in the empty folder `Assets/BNG Framework`.

# Specific cases 

## UI stuff
For example, the Tablet UI itself - `Assets/VR4VET\Components\Tablet\UI`
However, if one just wishes to use the tablet itself, instead go to  `Assets/VR4VET\Components\Tablet\Prefabs` and use the "New Tablet" object. You will have to enable the Main Menu panel in the prefab as of 11/07/2023.

Likewise with PauseMenu,or MultiUserUI, et cetera.

## Scenes
Core scenes can be found in `Assets/VR4VET/Scenes`.
It's highly recommended, when working simultaneously on the same scene, to make a copy of it instead, for less conflict errors. One can simply take turns and copy the changed objects from the target scene's clone to the target scene.


## Scenario content:
Scenario content can be found in the relevant repository, not in the Core repository.
When starting a new scenario, it is recommended to modularize the custom content by placing it in a folder named after said scenario. To make merging new content from the VR4VET core easier.


# List of used third party assets, libraries, et cetera

OpenXR

TextMeshPro

Bearded Ninja Games Framework

Fantasy Skybox FREE
