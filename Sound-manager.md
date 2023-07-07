# Sound Manager

The Sound manager prefab includes a SoundManagerScript with a Singleton. It only needs to exist in the initial scene, since it will be automatically transferred to any other Scene. 

There are 3 different audio sources you can use:

Effects Eg: Audio queue after completing a task, the sound of the UI, etc
Music Eg: A relaxing background track, a song, etc
Voices Eg: The voice on an NPC, the Voice of text to search, etc.

In order to play sounds from these 3 Audio-Sources you should use the following methods:
```
PlayEffect(AudioClip clip)
PlayVoice(AudioClip clip)
PlayMusic(AudioClip clip)
```