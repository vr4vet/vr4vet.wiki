# Multiplayer/Supervisor
## Imports (Should be set up already)
To use the multiplayer/supervisor assets, make sure PUN 2 ans Photon Voice 2 are imported. Once those are imported make sure you set up the PUN project under Window > Photon Unity Network > Highlight Server Settings. Set App Id PUN to '6d28e34f-bdeb-440c-a693-6e9ff7340de6' and App Id Voice to a7c24064-7fc5-4616-af4d-d847b029020d.

## Adding the managers
To start, add the Network Manager and the Voice Manager into the scene (The prefabs can be found under Assets > VR4VET > Components > multiplayer).
Make sure that the Network Player prefab is in Assets > Resources. It will also be included in the multiplayer folder but for the program to find it, it has to be in the Resources folder as well.

## Tracking an object
To add an object to be tracked, simply add the following components to the object
* Photon View (Set Ownership Transfer to Takeover)
* Photon Rigidbody View (Set all tickboxes to true)
* Request Ownership (script)

## Settings for voice chat
The voice chat can be tuned to your liking. This can be done in the speaker object which can be found in the network player prefab. Here are some of the important settings than can changed:
* Spatial Blend: one extreme is 2d sound, here every sound from all around you is evenly loud and comes from all sides. The other extreme is 3D sound where all sound comes from the direction of the source and none from other directions. A value somewhere in between is recommended.
* Min Distance (under 3D sound settings): Sound coming from closer than this distance do not become louder.
* Max Distance (under 3D sound settings): Sound coming from further than this distance do not become less.