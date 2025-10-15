# Page Creation in Progress
This guide is aimed towards developers and contains the following sections:
1. [Summary of PauseController.cs](#Summary-of-PauseController.cs)
2. [Where To Find PauseController.cs](#Where-To-Find-PauseController.cs)
3. [Code Overview](#Code-Overview)
4. [Editing of PauseController.cs](#Editing-of-PauseController.cs)

# Summary of PauseController.cs
# Where To Find PauseController.cs
## Access Through Unity Editor
## Access Through Local Directory System
## Location in the Scene
The PauseController.cs script is attached to the Player object in the Unity scenes, and can thus be found in the scene through the following steps:
1. Open the POINT VR project in the Unity editor
2. Ensure that you are in any scene, and **<ins>enter Play Mode</ins>** (if you do not enter play mode you will not be able to find the file)
3. Locate the Hierarchy window (this is where all the gameObjects in the scene are listed)
4. Expand the PlayerBase gameObject
5. Click on the Player(Clone) gameObject that is a child of PlayerBase
6. In the Inspector, look for Pause Controller (Script)
7. You can double click the PauseController.cs script in the Inspector to open it. The variables listed below it in the Inspector come from the public or serialized fields in the script. Each field holds data or references used by PauseController.cs. These fields will be described [below](#Code-Overview).
# Code Overview
# Editing of PauseController.cs