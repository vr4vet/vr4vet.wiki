# Navigation manager

In order to use the navigation system, add the **Player**. You can do this by assigning the player to the inspector of the NavigationManager.

Remember to bake the navigation areas. 
Go to Window -> AI -> Navigation and then press the bake button. Remember to check the areas where the player can walk or teleport on. The static option can be found in the inspector window of each object. Do the same for the obstacles in your scene.

![image](https://user-images.githubusercontent.com/8094167/220076330-05edaeb0-9a38-4be8-b5fd-c6250d3641c9.png)


## How can we give points to an activity?

You can give points to the player by using this code:

`TaskHolder.AddPoints(string activityName, string skillName, int points)`

Eg: `TaskHolder.AddPoints("Find  the  helmet",  "Accuracy",  20);`
This code line will give 20 points to the activity “Find the helmet” for the players Accuracy.

