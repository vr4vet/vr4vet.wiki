In VR4VET, we structure the task in data in the following format. Each task contains a Subtask, and each Subtask contains steps. You can find more information about this in the Methodology files. 

## Scriptable Objects (Task, Subtask, Skill)
We store the date on scriptable objects, so it's easy to store, change, and share the data. You create a new scriptable object by right-clicking on the project Folder > Create > Task. Please store your Scriptable Objects In the same Folder, Eg: "VR4VET/Components/Tasks/ScriptableObjects".

![image](https://github.com/vr4vet/vr4vet/assets/8094167/07cb38fc-a5af-4e5d-bd59-265722947585)

## Task
![image](https://github.com/vr4vet/vr4vet/assets/8094167/50ec9d09-8d74-4c87-a04e-1254c0b96c26)

## Subtask 
Steps are defined inside a Subtask to avoid too much clutter, plus we don't need to share steps.
The autocomplete functionality makes it so, that if you complete all the step repetitions, the state of the Subtask is also changed to completed.  
![image](https://github.com/vr4vet/vr4vet/assets/8094167/bb9e330a-76e1-4e75-b47f-2be1e38753ae)

## Skills
In skills, you also define the related subtaks 
![image](https://github.com/vr4vet/vr4vet/assets/8094167/0539f870-0996-4cb7-9ad0-859020236bfc)


# Changing the data in game.
During the experience you want to change the states to completed, add feedback etc. 
  
You can access and change the data through TaskHolder
` TaskHoder.GetSkills (skillname) `
` TaskHoder.GetTask (Taskname) `
Through the skills and task, you can also access the subtask by name, and the steps inside the Subtask the same way.
` Step GetStep(string stepname)` 

All the relevant are public for you to change, in addition there are some function you may want to use.   

### Task
- `bool CheckSubtaksCompleated()`
- `Subtask GetSubtask(string name)`


### Skills
- `private int GetArchivedPoints()`

### Subtask
- `Step GetStep(string stepname)`
- `bool Compleated()`  it returns the complated status , if the atocomplete box is selected it will return true when all it's steps are compleated
- `float GeneralPercent()`
- `void SetCompleated(bool isCompleated)`
- `void AddPoints(int value)`


### Step
- `void CompleateRep()`
- `float CompleatedPercent()`
- `void CompleateAllReps()`
- `void SetCompleated(bool value)`
- `void AddPoints(int value)`

Code Example 

```
    public GameObject DataHolder = new GameObject();
    void ExampleMethod()
    {
        TaskHolder dataHolder = DataHolder.GetComponent<TaskHolder>();
        //Add points to a subtask
        dataHolder.GetTask("Task1").GetSubtask("sub1").AddPoints(4);
        //compleating a task
        dataHolder.GetTask("Task1").Compleated = true;
        // pointer to a step that you maybe want to use often
        Step step1 = dataHolder.GetTask("Task1").GetSubtask("sub1").GetStep("grab box");
        //compleatee a rep of a step everytime that condition happens
        if (Thig_happens)
        {
            step1.CompleateRep();
        }

    }
```


# Data Holder prefab use in the Scene
Your project should have a Data Holder prefab in the first scene. The Data Holder prefab holds TaskHolder.cs which access the *Scriptable Objects* you want to use. This prefab also holds the NavigationManager.cs which is not working yet.

The [Tablet](tablet) also accesses the data through Data Holder, so the Tablet will not work if you have not defined the data via the Scriptable Objects in the Data Holder before. 

![image](https://github.com/vr4vet/vr4vet/assets/8094167/cb830e5d-5940-42b6-9afb-7ae0c685b1ed)

list of skills and task empty 

 
![image](https://github.com/vr4vet/vr4vet/assets/8094167/1b9cf922-c33b-4993-90b2-7053f9dcfd27)

There is no need to be concern about the Subtasks related to the Tasks and Skills since those are specified in their Scriptable objects.
However, make sure that the Skill related Subtasks exist inside of one of the Tasks.

   