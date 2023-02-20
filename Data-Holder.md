# Data Holder

This component holds and manages the Tasks, the Sub-tasks(Activities), and Skills.

Note: this system is going to be changed to have Skills, Tasks -> Subtask inside Tasks -> Steps inside Subtasks.

## Importing the Prefab

1. Go to VR4VET/Components/Tasks/Prefabs
2. Drag the **Data Holder** component into your first scene. 

## Scripts

This prefab consists of 2 Scripts 

1. Task Holder: where you add the Tasks and Skill you created as Scriptable Objects, and other related items.
2. Navigation Manager: Manage the navigation system that allows guiding the user to a particular Task.

![image](https://user-images.githubusercontent.com/8094167/220072523-cccb6316-cd76-450c-89a0-a18095c7dd67.png)


## Task Holder

After creating the Tasks and SKills as Scriptable Objets, you have to add them here. You need to add all the Skills that your activities have to avoid errors.

Each Task has a **Target** which is a Game Object that tells the navigation manager where this Task is. If you add a Target arrow will show in the direction of the Taks after clicking it. Note that you don't need to add a Target.
