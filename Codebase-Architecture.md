Note: All the VR4VET specific content can be found in `Assets/VR4VET/*`, anything else is either a library, plugin or an example for such things.
## General concerns
### Functionality requirements
* Modularity - the various prefabs we use should be able to be packaged separately and loaded into the various scenarios as UnityPackages. This simply means that functionality should be divided in the scripts pertaining to the various prefabs. Examples: Tablet, NPC, Player/VR Interface, et cetera.

### Quality attributes
* The Core should be well labelled and transparent- contributors should try to keep their additions to the folder of the feature they pertain to. For example, most components have both a regular Scripts folder, and a folder for the UI elements, for the sake of clarity. Make sure to abide by the [naming conventions](https://github.com/vr4vet/vr4vet/wiki/Naming-convention), as well as the [coding conventions](https://github.com/vr4vet/vr4vet/wiki/Coding-Conventions);
* Performance is a concern. VR isn't commonly used on low-end office PC that runs Windows XP, however, do try to take the optimal, least computationally intensive way to do things. Keep polygon count at a minimum as long as it fits the artistic style.

### Business requirements

The business requirements follow the goals and objectives defined in the [VR4VET project](https://vr4vet.eu).

Goal 1. Improving employability of youth

* Obj. 1.1 To make vocational education and career guidance a more engaging and interactive experience with original and innovative VR training and demonstration materials

* Obj. 1.2 To reach out and collaborate with vocational education and career guidance stakeholders during and after the project to facilitate the adoption of the new VR resources

Goal 2. Innovating vocational education and career guidance with a new type of VR training

* To support a higher-level objective: Obj. 2.1 To create a pedagogical approach for vocational education and career guidance based on the active participation in realistic workplace scenarios and developing a sense of mastery in the participants

* To support a higher-level objective: Obj. 2.2 To create a design methodology with processes for developing scenarios, content and VR interaction applicable to any profession

* Obj. 2.3 To set up and maintain a technical infrastructure for a sustainable open-source development process enabling in-kind contribution by interested community members during and after the project

* Obj. 2.4 To develop prefabricated resources and building blocks, so that the development process is simplified and the resultant VR apps are consistent

Goal 3. Innovating Higher Education via customer-driven and multidisciplinary project-based learning

* Obj. 3.1 To design educational projects for Higher-Education students following student-active learning and project-based learning approaches and enabling their participation in the development of the VR apps

* Obj. 3.2 To attract Higher-Education students from different relevant study programs to multidisciplinary and international teams

to support all objectives in this Goal: Goal 4. Facilitating the capacity building of Vocational Education and career guidance organizations:

* Obj. 4.1 To design a course and training materials on VR for Vocational Education

* Obj. 4.2 To design and evaluate an replicable course model on VR for Vocational Education

* Obj. 4.3 To organize three trainer workshops aiming at the participants to become proficient users of VR for Vocational Education


### Design and architectural patterns 
BNG Framework often uses the observer pattern, it is good to keep that in mind when handling user input and object interaction.
* Photon library uses the singleton pattern a handful of times.
* The Tablet uses singleton patterns, as there should be only one tablet inside a scene.
* In the case of scenarios, a recommendation would be the prototype pattern- having objects that create the desired object on resetting the task/subtask might be useful in recreating the initial state if one desires to have scenarios or areas in which the game state can be reset- say, if the player made the wrong choice and must undo their actions. Or if you wish to add the functionality to return to previous subtasks...



### Technical choices
* Many young people in today's labor market are playing games. For this generation, technology is a natural part of life, they are keen to use digital channels and social media to get information about potential study possibilities and jobs. At the same time, traditional professions and channels of communication ‘lag behind’ digitally and often rely on text-only presentation modes. Therefore, there is a need to explore new and more efficient ways to communicate with young job seekers through digital experiences and channels, as well as to facilitate engaging and safe working experiences [Ref](https://doi.org/10.1109/VR.2019.8798179). Virtual Reality was picked because it mitigates the usual dissociation people less familiar with technological media often experience when trying to use educational tools of this nature- VR on the other hand, is incredibly immersive, and a clear-cut superior choice for this purpose. 

* Unity is a very accessible tool. A second choice would be Godot or Unreal, however, the first is less known with fewer public libraries, especially for VR, while the latter, while being a very popular choice for AAA games, can often be very intensive on the system requirements.
Unity has the perfect mix of accessibility and an abundance of VR-related libraries, which made it the optimal choice for VR4VET.

* BNG Framework is has a quite exhaustive implementation of VR with numerous options allowing things like buttons or levers one can manipulate in a preset way, as well as loose free-standing physics objects. Very pleasant to work with.


## Specific cases 

### User Interface
For example, the Tablet UI itself - `Assets/VR4VET\Components\Tablet\UI`
However, if one just wishes to use the [Tablet](https://github.com/vr4vet/vr4vet/wiki/Tablet) itself, instead go to  `Assets/VR4VET\Components\Tablet\Prefabs` and use the "New Tablet" object. You will have to enable the Main Menu panel in the prefab as of 11/07/2023.

Likewise with [Pause Menu](https://github.com/vr4vet/vr4vet/wiki/pause-menu), or MultiUserUI, et cetera.

### Scenes
Core scenes can be found in `Assets/VR4VET/Scenes`.
It's highly recommended, when working simultaneously on the same scene, to make a copy of it instead, for less conflict errors. One can simply take turns and copy the changed objects from the target scene's clone to the target scene.


### Scenario content

Scenario content can be found in the relevant repository ([Blue Sector](https://github.com/vr4vet/Blue-Sector), [Construction sector](https://github.com/vr4vet/Construction-sector), [Cloud Engineering](https://github.com/vr4vet/cloud-engineering)), not in the Core repository.
When starting a new scenario, it is recommended to modularize the custom content by placing it in a folder named after said scenario. To make merging new content from the VR4VET core easier.


### Third party assets, libraries, etc

OpenXR

TextMeshPro

Bearded Ninja Games Framework

Fantasy Skybox FREE

## Proprietary Software

BNG (Bearded Ninja Games) Framework is proprietary software and thus cannot be stored on the online repository, you will need to put your own copy in the empty folder `Assets/BNG Framework`.
