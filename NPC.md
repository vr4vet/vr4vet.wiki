# How to add a NPC to a new scene
https://github.com/vr4vet/vr4vet/assets/69582478/c2086c3d-8e00-409f-88da-4b022347f2d5

## Add the necessary prefab:
- **NPCToPlayerReferenceM

anager** *(Will hopefully be replaced by BNG functionality in the future)*
  - This is a singleton, and is easily accessed from the other scripts
  - Holds object-reference that the NPC needs, but cannot be set in the prefab
  - You **need** to drag and drop the correct values here:
  - ![image](https://github.com/vr4vet/vr4vet/assets/69582478/5b844aae-01fb-453b-ab32-6042c87331e6)

## Create one or more NPCs through making one or more Scriptable Objects

![image](https://github.com/vr4vet/vr4vet/assets/69582478/b66dc1a2-d9a1-4e8a-87a6-4790ce76f895)

- Fill in the information as desired: 

![image](https://github.com/vr4vet/vr4vet/assets/69582478/155dd33d-2c15-4c77-91ca-f8d0c6afa8c0)

- **Name Of NPC:** Can be whatever, but is displayed in the name tag above the NPC's head
- **NPCPrefab:** There is only one NPC prefab currently, so use that one. This field should be prefilled.
- **CharacterModel:**
   - Look in the folder called CharacterModels and choose one that looks fitting 
   - Find and download your own humanoid model form the inter-webs, there is more information about this written further down
- **CharacterAvatar:** Choose the one corresponding to the model yo selected above
  - ![image](https://github.com/vr4vet/vr4vet/assets/69582478/d5264ada-780f-4718-869b-f7df6718683a)
- **VoicePresetIds:** The voiceSDK comes with a number of predefined voices (you can also make your own). Should normally be an integer in the range [0 , 21]
  - ![image](https://github.com/vr4vet/vr4vet/assets/69582478/def3a2c4-b59f-458b-a167-47dc85e189a3)
- **SpawnPosition:** The location the NPC spawns in at
- **SpawnRotation:** Which way should the NPC look when it first spawns in. You should only change the Y-value here.
- **ShouldFollow:**
  - *False:* The NPC stands still (has idle animation)
  - *True* The NPC will follow after the Player at a distance specified by the FollowThePlayer script which is a component on the NPC prefab. It looks like this:
  - ![image](https://github.com/vr4vet/vr4vet/assets/69582478/af3a2276-7b31-4db8-b761-c1b7f3f9c394)
    - *Start Following distance*: If the NPC is further away from the Player than this, then the NPC will move in closer
    - *Personal Space Factor:* The Npc will never move closer to the Player than this distance. The player can of course move closer to the NPC, if they wish to. 
- **Dialogue Trees SO:** A list of dialogues which the NPC can talk about to the player. Same as the list below, just different format. This is using the Scriptable Object called DialogueTree. It looks like this:
  - ![image](https://github.com/vr4vet/vr4vet/assets/69582478/0d0ab3a5-0eb5-4fbc-9a15-a604d1395947)
  - ![image](https://github.com/vr4vet/vr4vet/assets/69582478/3f89d716-ce22-47b3-9f3a-5c6a596b2c42)
  - You can add lots of dialogue segments, ending in a question where each answer leads to a new (or old) dialogue segment.
  - The JSON-dialgue-list below gets added to the DialogueTree-list.
  - The script **Coversation controller** holds the NPC dialogue trees and has methods for changing between them, add adding more dialogues.  
- **Dialogue Trees SO:** A list of dialogues which the NPC can talk about to the player. Same as above, just different format. This is using JSON.
  - ` {
	"sections": [
		{
			"dialogue": [
				"Learn more about the Button spawner script here",
				"The script is located at the root element of the NPC prefab. ",
				"It generates buttons according to the answer options in the dialogue tree. "
			],
			"endAfterDialogue": false,
			"branchPoint": {
				"question": "You can have 1 button",
				"answers": [
					{
						"answerLabel": "OK",
						"nextElement": 1
					}
				]
			}
		},
		{
			"dialogue": [
				"By having two buttons, we can add the option to repeat this portion of the dialogue. ",
				"(You could go back to any portion of the dialogue, but let's not)"
			],
			"endAfterDialogue": false,
			"branchPoint": {
				"question": "Are you ready to proceed?",
				"answers": [
					{
						"answerLabel": "No, repeat the info",
						"nextElement": 1
					},
					{
						"answerLabel": "Yes, onwards!",
						"nextElement": 2
					}
				]
			}
		},
		{
			"dialogue": [
				"The button text should scale pretty well depending on how much text there is in the answer-options."
			],
			"endAfterDialogue": false,
			"branchPoint": {
				"question": "Shall we move on?",
				"answers": [
					{
						"answerLabel": "No, repeat the info",
						"nextElement": 2
					},
					{
						"answerLabel": "Yes",
						"nextElement": 3
					},
					{
						"answerLabel": "Yes, I would very much like to proceed. Nothing would make me more happy. Thank you so, so much! Let us move forward!",
						"nextElement": 3
					}
				]
			}
		},
		{
			"dialogue": [
				"The maximum number of buttons is currently 4.",
				"The reason is that the buttons have to be big enough to display the text, and there is limited space on the dialogue-display. ",
				"If you want more than 4 buttons, then you have to modify the script yourself."
			],
			"endAfterDialogue": false,
			"branchPoint": {
				"question": "That was all. What to do you want to do?",
				"answers": [
					{
						"answerLabel": "Repeat the last section",
						"nextElement": 3
					},
					{
						"answerLabel": "Go back to the start",
						"nextElement": 0
					},
					{
						"answerLabel": "Bye",
						"nextElement": 4
					},
					{
						"answerLabel": "Goodbye",
						"nextElement": 5
					}
				]
			}
		},
		{
			"dialogue": [
				"Bye, bye!"
			],
			"endAfterDialogue": true,
			"branchPoint": {
				"question": "That was all. What to do you want to do?",
				"answers": [
					{
						"answerLabel": "Repeat the last section",
						"nextElement": 3
					},
					{
						"answerLabel": "Go back to the start",
						"nextElement": 0
					},
					{
						"answerLabel": "Bye",
						"nextElement": 2
					},
					{
						"answerLabel": "Goodbye",
						"nextElement": 2
					}
				]
			}
		},
		{
			"dialogue": [
				"Goodbye to you too!"
			],
			"endAfterDialogue": true,
			"branchPoint": {
				"question": "That was all. What to do you want to do?",
				"answers": [
					{
						"answerLabel": "Repeat the last section",
						"nextElement": 3
					},
					{
						"answerLabel": "Go back to the start",
						"nextElement": 0
					},
					{
						"answerLabel": "Bye",
						"nextElement": 2
					},
					{
						"answerLabel": "Goodbye",
						"nextElement": 2
					}
				]
			}
		}
	]
}`
  - The JSON-dialgue-list gets added to the DialogueTree-list above.
  - The script **Coversation controller** holds the NPC dialogue trees and has methods for changing between them, add adding more dialogues.  
- **Runtime Animation Controller:** The default one is called *NPCHumanoidAnimationController*
  - There is room for using other runtime animation controllers here, however the different NPC scripts may need some modifications to stop complaining. Several of the scripts expects to find certain animation parameters and will complain otherwise. So be aware.

## To spawn in the NPC you need to add the prefab called NPCSpawner into the scene
- Here you specify which NPCs you want to spawn in this scene
- If you want a NPC to have a certain behavior beyond what you are able to specify in the Scriptable Object, then you should add a script to the NPCSpawner in the scene, where you specify this. Such as I have done with the script you can see below called *Specialized NPC Behavior Demo*
- ![image](https://github.com/vr4vet/vr4vet/assets/69582478/4c5de699-2993-4906-90ca-2d54a4138b40)

## After all that is done, you can press play and you will have your NPC looking something like this:
![image](https://github.com/vr4vet/vr4vet/assets/69582478/567bdad4-2a80-4e6e-8170-d20e7dca81f4)

https://github.com/vr4vet/vr4vet/assets/69582478/87e903fa-b1d6-4ba7-a93b-4fd4aa4b4d2b

- NPC with specialized behavior. Evelyn will only follow after you on the platform.  

# More information that may be helpful
## Dialogue Trees, DialogueBoxController, ConversationController
- A dialogue will start when the Player is within a certain radius of the NPC
- The player can always exit the dialogue by clicking on the Exit-Button
- If the players moves in and out of the radius, then the dialogue will pop up again.
- A question can currently have a maximum of 4 buttons. If you want more buttons then you have to change the *ButtonSpawner* script yourself. You can find it on the NPC prefab. 
  - ![image](https://github.com/vr4vet/vr4vet/assets/69582478/4fc2ff2c-4826-441e-bc5b-404e7743271a)
- The methods in the script *conversation controller* can be used to add more dialogues to the list and move between them. The NPC will signal to the player that it has a new and exciting dialogue, by waving both hands in the air. 

## Animation and Models from Mixamo
[All animations and models are downloaded from mixamo for free](https://www.mixamo.com/#/)

#### The animations are downloaded with the following information:

- Y bot / X bot as the character 
  - (The rest of the characters may have buged out rigs, not proporly set to T-pose)
- In place: True
- FBX for Unity (.fbx)
- Without skin
- 30 frames per second
- No keyframe reduction (none)

#### The models have been downloaded with these settings:

- FBX for unity (.fbx)
- T-pose

#### Both animation and characters, the following has been modified in Unity:

- The rig from generic to **humanoid** 
  - (If you run the animation now, you will quickly see if the rig is bugged or not. Look at the feet)
- I have generated the avatar (used later in the animator component)
- I have turned on loop for all the animations
- I have set Root Transform Rotation parameters
  - bake into pose: true
  - based upon: Original

For the models you also need to extract the textures.

![image](https://github.com/vr4vet/vr4vet/assets/69582478/c18e6e06-038e-4e6b-9039-8b488989a2ff)

## Text-To-Speech

[Meta's own Voice SDK Documentation can be found here.](https://developer.oculus.com/documentation/unity/voice-sdk-overview/)

- Text-To-Speech works through the Wit.ai SDK, which is designet for Quest XR
  - In the Unity Navbar, under the Oculus tab, there is a tab for the Voice SDK.
  - In here you will find guides for configuration and setup.
- The VR4VET project uses one key for setup to the Wit.ai service, which determines which "configuration" we use.
- To edit the configuration you will need the VR4VET Meta login and change it in Wit.ai

### How to set up TTS

- In the Oculus/Voice SDK tab, go to voice hub and then Configuration. 
  - If needed enter the Wit.ai key to open the configuration.
- When in your scene, right click in the assets area: Create/Voice SDK/TTS/Add Default TTS Setup
- In the scene hierarchy you should now have a TTS object, which contains a TTSWitService object and a TTSSpeaker object.
- The TTSWitService handles communication with the Wit.ai server, and local cache settings
- The TTSSpeaker object is an object that outputs TTS
  - The TTSSpeaker can be dragged out of the TTS object and onto whatever or whichever NPC you want it attached to
  - The TTSSpeaker has a TTSservice reference that should always be connected to the TTSWitService
  - You only need one TTSWitService but can have multiple TTSSpeakers. TO create more use Create/Voice SDK/TTS/Add TTS Speaker to Scene

### Connect the TTS Speaker to an NPC

- Drag a TTSSPeaker object into the NPC object
- The NPC has a script for Dialogue Box Controller. Here all dialogue is sent before being shown to the player
- Click on the NPC object and scroll down to Dialogue Box Controller
  - There is an empty reference to a TTS Speaker
  - Drag and drop the TTSSpeaker you want this NPC to use into this reference

### Modifying the TTS output

- Click on the relevant TTSSpeaker you want to modify
- Choose the Voice Preset that you think fits most, these are premade by Wit.ai
  - The TTSSpeaker object contains a TTSSpeaker Audio object.
  - Here you can chose which priority the TTS audio has, the volume, the panning, spatial blend (2D and 3D audio) and reverb.
    - The 3D sound settings can be used to modify how the audio reacts to the 3D space, volume distance etc...

## Follow the Player Script

- Enable walking
  - Find the navigation window by clicking: window -> AI -> Navigation. In this window can you specify which areas of the map the NPC can walk on. So each time you make a change to the landscape of the map, you need to press bake here in the tab.
  - Ensure that the ground is walkable. Click on the ground, in the navigation tab go to Object. Make sure "Navigation Static" is enabled, Navigation area is set to Walkable.

- Who should the NPC follow?
  - First ensure that the prefab called **NPCToPlayerReferenceManager** is in the scene
  - Look at the script component called **NPCToPlayerReferenceManager**. Drag and drop the tracking target into the field called PlayerTarget.There can only be one player in each scene (singleton). E.g. for the prefab called "XR Rig Advanced VR4VET" drag the CameraRig into the player-field of the script.

### Modifications

- You can change the *personal space factor* and the *StartFollowingRadius*
  - If you leave the NPCs look radius they will start to follow you
  - The NPC will stop following you if you are within the personal space factor - radius.
- You can disable the follow-feature by setting the bool called *ShouldFollow* to false


