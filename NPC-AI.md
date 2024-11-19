NPC AI is a newer version of the existing NPC prefab that adds the ability for users to converse with the character in game. It also changes the behavior and look of the dialogue box to allow for conversations to take place in between scripted dialogue. The default behaviour of NPC conversations is a scripted, pre-written dialogue the user has to click through. The text in this dialogue is read aloud by the NPC, but the user is unable to ask the NPC to repeat itself or discuss the themes of the dialogue.

The NPC AI prefab makes the scripted dialogues dymanic by allowing users to converse with the NPC at any point in a scripted dialogue, and then continue the scripted dialogue once they are satisfied. The user's input is transcribed locally and processed by OpenAI's GPT Mini 4.0. A global and NPC-specific context prompt can be defined to make sure they behave in line with what is expected from a character in a VR application. Importantly, user speech is not sent to any API, as the transcription happens locally. Additonally, each individual NPC AI in the scene will remember what it and the user have said to each other.

![NPC telling the user to press B to converse](https://github.com/user-attachments/assets/542939d7-ecbf-4975-8791-1df357da2f0c)

In the image above we can see an example of a scripted conversation that allows the user to converse. Pressing the arrow button will continue the scripted conversation. The user can keep talking for as long as they like, and redo the entire scripted conversation after going through all the parts.

![NPC listening to the user](https://github.com/user-attachments/assets/b73a1175-ce02-4542-88ce-007e885feb29)

Upon pressing the 'B' button as instructed, a microphone icon will be animated in the top left corner of the dialogue box. The NPC will also display a listening animation where they nod their head.

![NPC replying to the user](https://github.com/user-attachments/assets/f419dcc0-416f-441a-a58e-c707c2c5e5b2)

After receiving a response from OpenAI's API based on what the user said, the response will be shown in the dialogue box. Here the NPC's context has been set as it being a worker in a fish factory, with the goal of guiding the user.

![Transcript of user speech](https://github.com/user-attachments/assets/cd481628-fb0c-42f4-b78a-2e0371816268)

While awaiting the response, the dialogue box will show a loading animation, and the user can see a transcript of what they said as subtitles. Here the application is running in emulator, so the hands overlay some of the transcript.

# How to import NPC AI to other projects
1. Download the NPC AI .unitypackage and Whisper .zip files from [releases](https://github.com/vr4vet/vr4vet/releases/tag/npcai-v1.0).
2. In Unity, go to Assets -> Import Package -> Custom Package, then select the .unitypackage file you downloaded.
3. Unzip the Whisper folder you downloaded.
4. In Unity, go to Window -> Package Manager -> + -> Add package from disk, then select the .json file within the Whisper folder.
5. As the NPC uses OpenAI, it is neccesary to include an OpenAI key in the project. To do this, create a new .env file at root level. Then write "OPENAI_API_KEY = your key" without the quotation marks and hit save. It will look something like pictured below.
![ENV](https://github.com/user-attachments/assets/07b3a8a8-c163-4560-8c54-0b92d946cff7) 
6. That's it. In the event of any errors, the "How to setup NPC AI from scratch" section prove helpful.

## Importing to Blue Sector
As changes have been made to assets the NPCs rely on within both the VR4VET and Blue Sector repositories, importing to Blue Sector requires careful consideration. At the time of writing this, a PR has been created from the _npcai-unitypackage_ branch. "Tasks" under Assets/VR4VET/Components/Tasks has been toggled when importing the .unitypackage file to this branch, but otherwise things have been left as-is. The PR should showcase which assets have been changed. We reccommend someone with experience working on Blue Sector reviews these changes and only imports the neccesary assets when importing the package.

# How to add an NPC AI to your scene
_Assumes you have already imported the NPC AI package as explained above._
1. In the scene you want to add an NPC AI prefab to, create a ![TranscriptionManager](https://github.com/user-attachments/assets/53da9266-817e-4a22-a05b-0c4930601fec) game object.
Add the following scripts to the component: "Transcribe", "Microphone Record" and "Whisper Manager". Change the Strategy under the Whisper Manager to use beam search for better performance. Also uncheck the "Echo" option under Microphone Record. 
2. In the same scene, create a 
![SubtitleUI](https://github.com/user-attachments/assets/be9e8294-0a28-4e1c-98a5-db28015c0973)
game Object with the following components: "Rect Transform", "Canvas", "Canvas Scaler", "Canvas Follow" and "VR Canvas". Set the Canvas Render Mode to World Space, and the game object Layer to UI. Set the Rect Transform Width and Height to 1250 and 600 respectively, and change the X and Y Scale to 0.005.
3. Create a
![Subtitle](https://github.com/user-attachments/assets/05345b33-eef7-4516-8e00-53af599e8f12)
 game object as a child of 
![SubtitleUI](https://github.com/user-attachments/assets/4ebb6d3d-717e-4b56-b9b1-492d2ea77134)
 with a Rect Transform and TextMeshPro - Text(UI) component. Set the Width and Height to 350 and 50. Also enable Wrapping, Center Align and Auto Sizing in the TextMeshPro component.
4. Create an NPCScriptableObjects -> NPC as described on the NPC wiki page. Make sure to select the NPC AI prefab and not the NPC prefab.

![NPC example](https://github.com/user-attachments/assets/96d97759-3746-4211-9081-48b0df3e3ee6)
![NPC example](https://github.com/user-attachments/assets/932b74e4-96fd-425c-b2c7-dc2c4c896b95)

5. Add the object you just created to the scene's NPC Spawner, and you should be good to go.

![NPC Spawner](https://github.com/user-attachments/assets/df49a760-51a9-4256-a8ba-8260a445c684)

# Customization

## Keyboard and VR inputs
On desktop, pressing the 'L' key will rotate between the following languages for transcription and the response: English, Norwegian, German and Dutch, in that order. Pressing 'U' will toggle the visibility of the transcription subtitles. Lastly, pressing 'E' on desktop and the 'B' button in VR will enable microphone input when a user is within range of an NPC AI. The intention is for the 'L' and 'U' keys to be moved to the main menu in projects where it is present. Additionally, users will need to hold down the microphone key for a few seconds before (and ideally after) they talk, to ensure Whisper gets enough time to successfully transcribe the data.

## Control when users can talk
The "Interruptable" toggle on dialogue tree elements (in the editor) will enable or disable the ability for users to speak to the NPC AI on each item. This will display "Press B to talk" in the dialogue box, and show an animated microphone icon while the user is holding 'B' in VR or 'E' on desktop. Enabling "End After Dialogue" will add a generic "That is all I have to say" dialogue at the end of the dialogue tree, with the option for users to redo the conversation by pressing the refresh icon.

![Interruptable elements](https://github.com/user-attachments/assets/b663e288-c7dd-4256-8317-b447515867ff)

## How to switch from OpenAI to Wit.ai TTS
From our experience, Wit.ai offers faster transcriptions while OpenAI offers better quality. To switch between them, select an NPC AI in the NPC Spawner, and change the TTS Provider under the Dialogue Tree JSON component. Additional TTS providers can be added by creating a function in the AIResponseToSpeech script, and adding the provider to the available editor options.

![TTS](https://github.com/user-attachments/assets/6fb4ac1d-bd77-456c-9438-9b21fbc6a8c5)

## How to change voice presets
Whether Wit.ai or OpenAI is chosen, navigate to the specific NPC AI in the NPCSpawner and select one of the available presets in the drop-down menu under the Dialogue Tree JSON component. 

![Skjermbilde 2024-11-11 115005](https://github.com/user-attachments/assets/a1691cca-7d32-4106-a9a9-3786d8425321)
![Skjermbilde 2024-11-11 115017](https://github.com/user-attachments/assets/5dc1aa71-e378-48b7-ac04-83d50bff35e0)


## How to change the transcription weights
Whisper offers a wide variety of model weights for transcription. The "tiny" model is the largest one that can be committed directly to GitHub. Using larger models is entirely possible, but will require keeping these files on your local drive (or alternatively splitting the binary files). We have tested a multitude of the available weights, and do not recommend using larger weights than "base". In other words, the "tiny" and "base" perform well, but larger models may take a long time to produce transcripts. 

You can download other model weights from https://huggingface.co/ggerganov/whisper.cpp/tree/main. Simply place the binary file at Assets/StreamingAssets/Whisper, and change "Model Path" accordingly on the TranscriptionManager's Whisper Manager component in the editor.

![Whisper path](https://github.com/user-attachments/assets/46aaa19d-ed1d-4552-aacc-919fb583cb9c)

## How to add more languages
OpenAI's Whisper and TTS services offers a wide variety of languages. Adding a new language is as simple as including one more language code in the _Transcribe_ class' _languages_ array, given that OpenAI supports it. Please note that Wit.ai might not support the same additional languages as OpenAI. In the image below, Danish has been added as a language option.

![Skjermbilde 2024-11-16 192230](https://github.com/user-attachments/assets/fb66b400-c25e-4dfc-abec-d40c96880607)

## How to add more "No internet connection" audio files
Currently when the user loses internet connection and attempts to converse with the NPC AIs, the audio "You do not have internet connection" will be played in the currently used language. Only one voice preset is used for this - which might not be the same as the one currently used by the NPC. To ensure all presets are covered, a total of 92 audio files will need to be downloaded and put in the Resources folder. Naturally, we felt this was exessive, but the possibility is still there. Some logic within the _AIRequest_ class will also need to be updated to allow this.

# Known problems
* Clicking the microphone button will briefly stutter the game. This is a know input issue in Unity 2019, and is patched in later versions. If the microphone is active constantly (say if the user happens to be on a video call while playing the game), the game will not stutter.
* If the microphone button is not held down sufficiently long enough, Whisper will not be able to produce a transcript. The NPC AI will let the user know it did not understand them in this case. We reccomend informing users to hold down the microphone button for at least a second before speaking. Alternatively, the "Please check your microphone" response could be replaced by "Please ensure you are holding down the microphone button for a few seconds".
* Whisper's "tiny" and "base" weights work well with English and German, but they are not great at interpreting Norwegian or Dutch. The accuracy can be improved by using larger weights, but this will come at the cost of processing time.
* Wit.ai can be exeptionally hard to understand in Norwegian.

# Coding conventions
The [vr4vet coding conventions](https://github.com/vr4vet/vr4vet/wiki/Coding-Conventions) have mostly been followed, with the exception of variable names. Variable names in this package generally use camelCase, but references to the package's AI classes (i. e. AIConversationController.cs) are PascalCase and prepended with an underscore.

# How to setup NPC AI from scratch
In the event that importing the packages is not possible, follow the steps below in chronological order to manually set up the prefab. The term "paste" is here used to describe copy-pasting the relevant files from the NPCAI branch in the VR4VET repository into the same location (path) in the target repository (and naturally creating the necessary folders when needed).

1. As the NPC uses OpenAI, it is neccesary to include an OpenAI key in the project. To do this, create a new .env file at root level. Then write "OPENAI_API_KEY = your key" without the quotation marks and hit save. It will look something like pictured below.
![ENV](https://github.com/user-attachments/assets/07b3a8a8-c163-4560-8c54-0b92d946cff7) 

2. Under vr4vet/Assets/Resources, paste the "AudioFiles" folder and its subfolders. This contains audio files that plays when attempting to converse with the NPC after internet connection has been lost.

    ![Audio files](https://github.com/user-attachments/assets/02126c4d-a51e-467e-9276-ed0b72dce86b)

3. Under Packages, copy over the entire "Whisper" folder, as depicted below. This is neccesary as we have made changes to the 3rd party Whisper Unity package we use for transcription, thus it cannot be imported the usual way. Next, add the Whisper model binary file to Assets/StreamingAssets/Whisper. Additional models can also be added here. The default is ggml-tiny.bin.

   ![Whisper](https://github.com/user-attachments/assets/dd1e0c93-210c-41f8-b418-ebaaee65081a)

   Make sure to also update the package-lock and manifest files accordingly, as shown below:

   ![Package-lock](https://github.com/user-attachments/assets/441a017e-6d5c-490b-9552-f910bb89f022)
   ![Manifest](https://github.com/user-attachments/assets/4dddd3a0-5f87-4142-ae8d-60d700f06a7a)

4. Replace the old NPC scripts in Assets/VR4VET/Components/NPC/Scripts/DialogueTree/ with their newer NPC AI versions.
5. Paste the NPC AI scripts and VR4VET Input Actions to Assets/VR4VET/Components/NPC/AI.

   ![NPC AI components](https://github.com/user-attachments/assets/38a51e7b-0eae-4da8-8613-dc477269be8c)

6. Paste the following files to Assets/VR4VET/Components/Tablet/UI/Textures/Tablet UI(New): "holdBtoRecord".png, "holdBtoRecordG.png", "mic.png" and "Replay.png". You do not have to use this location for saving these images. If you chose a different path, use this instead in step 8.

   ![Images](https://github.com/user-attachments/assets/cc5e0213-05de-4161-8667-11a74a119cce)

7. Create the NPC AI prefab either by copying the existing NPC prefab and adding new scripts, or by pasting the NPC AI prefab. If you paste the NPC AI prefab, remove the unrecognized scripts. Then, for both methods, add the following scripts from Assets/VR4VET/Components/NPC/AI in the editor: AIConversationController and AIResponseToSpeech. Also add an Audio Source component, and the aforementioned VR4VET Input Actions. If you used the existing NPC prefab, also change the SetCharacterModel script to use the NPC AI prefab (this object) instead of the old NPC prefab.

   ![NPC AI prefab](https://github.com/user-attachments/assets/0c8a3a69-5347-4d9e-81aa-b40186ed8e3d)

8. Set the Microphone Icon of the prefab's AIConversationController component in the editor. To do this, first click on the "mic.png" file in unity and change Texture Type to "Sprite (2D and UI)". **Also do this for the other images you imported** (see step 6).

   ![Sprite 2D](https://github.com/user-attachments/assets/754da73b-9402-455a-a9c2-9e876ba31a92)

9. Next, create a MicIcon game object on the NPC AI prefab under BasicDialogueItems (left menu in the editor after double clicking the prefab). Add a Rect Transform component to the object, and set the Pos X and Pos Y values to -70 and 40 respectively. Then, add a Sprite Renderer component and drag the updated "mic.png" image to "Sprite" in the editor. Finally, drag the new game object into the Microphone Icon input under the AIConversationController script.

   ![Mic game object](https://github.com/user-attachments/assets/375d874d-fd4e-4a9b-b7c9-68b065ae8ce2)
   ![Mic editor](https://github.com/user-attachments/assets/a0ffe9f2-b820-484d-8d38-993ce237cb95)
   ![Mic editor](https://github.com/user-attachments/assets/3f2ec723-c95e-46b0-add4-93316fc41d83)

10. Repeat the previous step for the "holdBtoRecordG.png" image by creating a HoldBToRecordTxt game object, and set its Pos X and Pos Y values to 0 and -38. Lastly, drag the game object into the "Hold B To Talk Message" input in the Dialogue Box Controller component on the prefab.

   ![Record object](https://github.com/user-attachments/assets/4e57dbda-1b74-4889-94b0-3aae727ded82)
   ![Dialogue Box Controller](https://github.com/user-attachments/assets/90880bc1-42f4-4294-a86e-703828c9182a)

11. Similarly to the last two steps, create a RestartConversationButton game object with a Rect Transform component with X and Y positions 70 and 40. Next, add an Image component with the Source Image "Replay.png". Also add a Button component (make sure it uses the right kind), and drag the game object into its Target Graphic input in the editor. Lastly, add an On Click function that runs the DialogueBoxController.RestartConversation function.

   ![Restart object](https://github.com/user-attachments/assets/db4ff3e6-13c2-4a39-b8e1-31deff5225c0)
   ![Restart editor](https://github.com/user-attachments/assets/47da126d-d45b-422c-9836-01cf7672b420)

   ![Restart editor](https://github.com/user-attachments/assets/912c586c-ad0c-465f-a904-6f3da79cdf12)

12. On the NPCSpawner prefab, add a Player Input component with the VR4VET Input Actions. This is to ensure scenes with multiple NPC AI prefabs behave as intended. Here you can also set the global context.

   ![NPCSpawner](https://github.com/user-attachments/assets/3bda6fc8-c853-4047-8fa2-7227a00bf670)

13. Update the NPC Humanoid Animation Controller in Assets/VR4VET/Components/NPC/Animations. To do this, add a isListening boolean, and create a Listening - Conversation State in the editor. Paste the Thoughtful Head Nod animation into Assets/VR4VET/Components/NPC/Animations/Gestures, and connect it to the state under Motion. Add one transition from the Blend Tree to the state, and two from the state to the Blend Tree. Set isListening to false going from the state to the tree, and to true in the other direction.

   ![Animation boolean](https://github.com/user-attachments/assets/a3f36b58-3ef0-46cd-944f-a113ec5054a1)
   ![Animator](https://github.com/user-attachments/assets/c4c6ba9d-38f1-46c8-bf04-6f1d5efeac48)
   ![State components](https://github.com/user-attachments/assets/0b139bda-223d-42b1-b6a0-0e34dc57b1c2)
