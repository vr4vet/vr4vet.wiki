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



## Navigation manager

In order to use the navigation system, add the **Player**. You can do this by assigning the player to the inspector of the NavigationManager.

Remember to bake the navigation areas. 
Go to Window -> AI -> Navigation and then press the bake button. Remember to check the areas where the player can walk or teleport on. The static option can be found in the inspector window of each object. Do the same for the obstacles in your scene.

![image](https://user-images.githubusercontent.com/8094167/220076330-05edaeb0-9a38-4be8-b5fd-c6250d3641c9.png)



## How can we give points to an activity?

You can give points to the player by using this code:

`TaskHolder.AddPoints(string activityName, string skillName, int points)`

Eg: `TaskHolder.AddPoints("Find  the  helmet",  "Accuracy",  20);`
This code line will give 20 points to the activity “Find the helmet” for the players Accuracy.

