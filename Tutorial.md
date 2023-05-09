The tutorial was first made as a way to introduce players to the mechanics of the blue-sector app, but later repurposed to be used in all VR4VET apps.


The tutorial is made to mainly introduce the player to the primary mechanics, but can also be used with tasks if wanted/needed.



The tutorial works by cycling through all elements in a list, this list is made of GameObjects, though the list accepts all gameobjects it does removes all gameobjects in the list that doesn't have the "TutorialEntry" script attached.


The tutorial works by activating and deavtivating the elements in the list (Thus all children also)


To move to the next element you simply call the MoveNext() method of the current TutorialEntry script, not the main Tutorial script as the TutorialEntry method verify that it is actually the current element