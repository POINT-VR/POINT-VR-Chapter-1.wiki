# This Page is Currently Under Construction
This guide is aimed towards developers and contains the following sections:
1. [Prefab Overview](#Prefab-Overview)
2. [Summary of the Player Prefab](#Summary-of-the-Player-Prefab)
3. [How to Access the Player Prefab](#How-to-Access-the-Player-Prefab)
4. [Ways to Use the Player Prefab](#Ways-to-Use-the-Player-Prefab)
5. [When to Edit the Player Prefab](#When-to-Edit-the-Player-Prefab)

# Prefab Overview
Unity Prefabs are a great tool for re-using GameObjects throughout a scene or multiple scenes by allowing them to have multiple instances with each instance being in sync. Prefabs have a myriad of benefits over simply making copies of a GameObject:
*  Prefabs allow you to instantly make changes across all instances of a Prefab by just changing the prefab asset (no need to change each copy one by one)
* Prefabs help keep cleanliness in the Editor (no duplicated objects and cluttering of scenes with redundant data)
* Prefabs keep Version Control easy (prefabs have their own .prefab files which allows for easy management of changes through Git)
* Performance Optimization, especially in larger projects
* With prefabs you can easily instantiate new GameObjects from the assets at runtime
* Much more

For this reason, we use many of them throughout our project:

![](https://github.com/user-attachments/assets/eb368104-67a2-45b8-8057-fa1597bc9ce6)

More detailed information can be found here: https://docs.unity3d.com/6000.1/Documentation/Manual/Prefabs.html
# Summary of the Player Prefab
# How to Access the Player Prefab
The Player Prefab can be found in general with the other prefabs in the Unity editor, in its file location, or in the scenes themselves in Play Mode  
## General Access Using Favorites
1. Open the POINT VR project in the Unity editor
2. Locate the Project window (usually located at the bottom of the Unity Editor)
3. Click on the Favorites section, then select All Prefabs to view all prefab assets.
4. Double click on the Player Prefab located among the other prefabs on the right

![](https://github.com/user-attachments/assets/723d3d33-b62b-4e6a-ba92-fe4218ec02a7)
## Access Through File Location
1. Open the POINT VR project in the Unity editor
2. Locate the Project window (usually located at the bottom of the Unity Editor)
3. Expand the Assets Folder in the file heirarchy
4. Expand the POINT Folder under Assets
5. Click on the InputAssets folder under POINT
6. Double click on the Player Prefab located among the scripts and other assets on the right

![](https://github.com/user-attachments/assets/3a1ea2bc-e989-454d-98a4-eb031991012a)
## Accessing the Player Prefab in the Scene
# Ways to Use the Player Prefab
# When to Edit the Player Prefab