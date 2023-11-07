Note: All the VR4VET specific content can be found in `Assets/VR4VET/*`, anything else is either a library, plugin or an example for such things.


# Specific cases 

## User Interface
For example, the Tablet UI itself - `Assets/VR4VET\Components\Tablet\UI`
However, if one just wishes to use the [Tablet](https://github.com/vr4vet/vr4vet/wiki/Tablet) itself, instead go to  `Assets/VR4VET\Components\Tablet\Prefabs` and use the "New Tablet" object. You will have to enable the Main Menu panel in the prefab as of 11/07/2023.

Likewise with [Pause Menu](https://github.com/vr4vet/vr4vet/wiki/pause-menu), or MultiUserUI, et cetera.

## Scenes
Core scenes can be found in `Assets/VR4VET/Scenes`.
It's highly recommended, when working simultaneously on the same scene, to make a copy of it instead, for less conflict errors. One can simply take turns and copy the changed objects from the target scene's clone to the target scene.


## Scenario content

Scenario content can be found in the relevant repository ([Blue Sector](https://github.com/vr4vet/Blue-Sector), [Construction sector](https://github.com/vr4vet/Construction-sector), [Cloud Engineering](https://github.com/vr4vet/cloud-engineering)), not in the Core repository.
When starting a new scenario, it is recommended to modularize the custom content by placing it in a folder named after said scenario. To make merging new content from the VR4VET core easier.


# Third party assets, libraries, etc

OpenXR

TextMeshPro

Bearded Ninja Games Framework

Fantasy Skybox FREE

## Proprietary Software

BNG (Bearded Ninja Games) Framework is proprietary software and thus cannot be stored on the online repository, you will need to put your own copy in the empty folder `Assets/BNG Framework`.
