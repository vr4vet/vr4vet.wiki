# 360VideoPlayer

This repository contains the 360 degree video player prefabs project which is used in all virtual practice apps. This can be used in all VR project that is developed with XR Plugin. It can be used in OpenVR too with some small code changing.

# Importing the prefab
1. In Unity, right click on the project panel and then Import Packages -> Custom Package
2. Select the 360VideoPlayer prefab you downloaded.
3. Now you have a new folder “360VideoPlayer” with some subfolders.
4. Drag “VideoManager” prefab from 360VideoPlayer -> Prefabs folder to your scene.

![image](https://user-images.githubusercontent.com/8094167/220332764-81aadc43-f648-444e-9e9b-a21be6c0562d.png)


# Assigning the player
1. For adding a new “VideoObject” that will play a 360-degree video, you need to add a new “VideoObject” prefab to your scene. 
2. Then select it and under the “Video Object” component, assign your video in the “Video Clip” field.

![image](https://user-images.githubusercontent.com/8094167/220332783-eeb6a109-c99f-4c82-9b59-bef8d42a11df.png)


# 3D Layout setting for matching your video layout
Matching the 3D layout setting to the video layout settings will allow to display your video correctly. 

1. Select the correct “3D Layout” under the Skybox/PanoramicBeta shader. This shader is already assigned to the material “VideoSkyBox” which is located on 360VideoPlayer -> Materials.
2. Select VideoSkyBox on the project window and then choose the 3D layout from the rollover menu in the inspector window. (See the picture)

*Note:* The size of the render texture (in this prefab, it is named 4kRenderTexture) should be the same as your video size. As default, it is set to 3840 x 1920.

![image](https://user-images.githubusercontent.com/8094167/220332818-2e827de9-8f9b-41b9-9d06-c48e7159bc38.png)


# 3D Layout alternatives
Choose the correct render texture in the way that is displayed on the figures bellow.

### None

![image](https://user-images.githubusercontent.com/8094167/220332853-bca3d695-b441-4b9a-92a9-e30f637eb162.png)


### Over Under
![image](https://user-images.githubusercontent.com/8094167/220332867-b7f96cd6-e94a-42be-aab1-9aac685c0e8b.png)


### Side by Side

![image](https://user-images.githubusercontent.com/8094167/220332890-e80c4620-4a70-4c86-9348-c2b0065bdbae.png)
