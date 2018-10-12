

# Setup
This project was developed in Unity 2018.1.2f1. 
1. Clone this project.
2. Open the project in Unity.

# Scripts
* **CurrentSceneManagerScript:** To update the Round and Mana points text in the UI, as appropriate.

* **CursorScript:** To change the appearance of the cursor, between the default and the pointer-look, when the cursor is hovered over a clickable object (e.g. potions, journal, help menu).

* **JournalData:** To track and persist the information of potions that the player has already inspected. 

* **TutorialManagerDiagnose:** To manage the tutorial pop-up guides in the tutorial diagnose scene.

* **TutorialManagerExecute:** To manage the tutorial pop-up guides in the tutorial execute scene.

* **TutorialManagerInspect:** To manage the tutorial pop-up guides in the tutorial inspect scene.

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
* You would also need to make a copy of CanvasInspectLevel1 in your new level. For the scripts of the 

