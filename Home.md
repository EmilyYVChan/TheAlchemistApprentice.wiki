

# Setup
This project was developed in Unity 2018.1.2f1. 
1. Clone this project.
2. Open the project in Unity.

# Scripts
* **PotionScript:** Script that controls the behaviour of a potion when studied. To be attached to every potion in the Study stage in each level.

* **ExecutePotionScript:** Extends PotionScript, and controls the behaviour of a potion when operated. To be attached to every potion in the Operate stage in each level.

* **DiagnosePotionScript:** Extends ExecutePotionScript, and controls the behaviour of a potion when diagnosed. To be attached to every potion in the Diagnose stage in each level.

* **DialogueScript:** Provides functions to disable the dialogue game object and clean up its children. To be attached to the dialogue game object in every scene.

* **ExecutePathSelectScript:** Controls the behaviour of an initial input when selected in the Operate stage. This includes setting and highlighting the current execution path, clearing stoppers on the other execution paths etc. Upon initialisation, it sets its RunOneStep function as the listener for Run 1 Step button in the scenes. To be attached
to every clickable input in the Operate stage in each level.

* **PotionPathIndexPair:** An object class that contains a potion's name and a path index of an execution path in the Operate stage. Since a potion can be operated multiple times on diffierent execution paths (with different input combinations) in the Operate stage, both potion name and path index are needed to uniquely identify whether a formula has
been operated or not. This class is not attached to any game object, but is instantiated in code. It overrides Equals() to return true for any two PotionPathIndex objects that contain the same potion and the same path index.

* **LevelData:** This is a static data class that is purely used to persist data used across scenes in each level. Getter and Setter functions are provided for each data that it persists. ClearLevelData() should be called when leaving a level.

* **ResultBoundary:** A simple script that allows programmers to set the lower and upper boundary for granting one, two or three stars in the Diagnose stage. To be attached to the CanvasResult game object in the Diagnose stage in each level.

* **SceneLoader:** A script that provides various functions to load scenes. To be attached to the Main Camera game object in each scene. 

* **CurrentSceneManagerScript:** To update the Round and Mana points text in the UI, as appropriate.

* **CursorScript:** To change the appearance of the cursor, between the default and the pointer-look, when the cursor is hovered over a clickable object (e.g. potions, journal, help menu).

* **JournalData:** To track and persist the information of potions that the player has already inspected. 

* **TutorialManagerDiagnose:** To manage the tutorial pop-up guides in the tutorial Diagnose stage.

* **TutorialManagerExecute:** To manage the tutorial pop-up guides in the tutorial Operate stage.

* **TutorialManagerInspect:** To manage the tutorial pop-up guides in the tutorial Study stage.

* **Help (folder)**
     * **HelpController:** To manage the interactions when the player opens, explores and closes the help menu.

* **Journal (folder)**

     * **ComponentsListControl:** Updates the Components view in the Journal with the latest info about potions that the player has already inspected.

     * **JournalController:** To manage the interactions when the player opens, explores and closes the journal. 

     * **PathsViewControl:** Updates the Paths view in the Journal with the latest info about potions that the player has already inspected.

     * **SystemViewControl:** Updates the System view in the Journal with the latest info about potions that the player has already inspected.

     * **PotionNameToNumberMapper:** Provides the potion number (as shown in the UI) given the potion's name (as shown in the Unity Editor Scene Hierarchy). 


# To create a new level
_This is a rough guide on how to get started on creating a new level. We also recommend to look at Levels 1 and 2 as examples._
Each scene in the level needs...
* A SceneLoader script. We typically put this script as a component in the Main Camera object.
* A CurrentSceneManager prefab. 
* A Background prefab.
* For the scripts of button components in the following prefabs, please follow exactly as per Levels 1 or 2)
     * A CanvasJournal prefab 
     * A JournalController prefab
     * A CanvasHelp prefab
     * A HelpController prefab
* You would also need to make a copy of CanvasInspectLevel1 prefab in your new level's Study stage. For the scripts in this prefab, please follow exactly as per Level 1 except for the following required modifications:
     * RoundButtons --> Button(Script) component --> On Click() should load the appropriate scene when the Study/Operate/Repair button is clicked.
     * TopPanelInspect should be updated with the max available Mana points (for the Study stage of the level) and the expected product (icon and text). 
     * Create the UIs of the formulas on the graph in the Study stage, for when the player has clicked on potions. 
     * Please do a similar thing for your new level's Operate and Repair stage as well. 
* Design and create the three Graph objects for the level (e.g. Level1GraphInspect, Level1GraphExecute, Level1GraphDiagnosis for the Study, Operate and Repair stage respectively). The scripts that are required to be attached to objects are described in the **Scripts** section earlier.


# Credits
Most images of the alchemy elements in the game are credited to [Little Alchemy](https://littlealchemy.com/)