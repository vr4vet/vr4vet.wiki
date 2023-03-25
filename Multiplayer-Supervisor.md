# Multiplayer/Supervisor
## Adding the managers
To start, add the Network Manager and the Voice Manager into the scene (The prefabs can be found under Assets > VR4VET > Prefabs > multiplayer).

## Tracking an object
To add an object to be tracked, simply add the following components to the object
* Photon Rigidbody View (Set all tickboxes to true)
* Photon View (Set Ownership Transfer to Takeover)
* Request Ownership (script)
