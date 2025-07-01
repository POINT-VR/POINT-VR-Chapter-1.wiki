# Instructions for building the APK file

## General Building Procedure

1) If this project was kept open in the editor since the last build, you may skip to Step 5
2) In the Build Settings, open Player Settings
3) Open Publishing Settings
4) Put in the keystore password (twice) [dm Sonali for the password]
5) Open Build Settings
6) Select Build
7) Ensure that you are placing your build in the Builds folder of the project folder

## If Building for the First Time
1) Open Unity Hub
2) Go to Installs
3) Go to version 2019.4.20f1, the version used for our project
4) Add modules

<img src="https://user-images.githubusercontent.com/69097387/233806378-5ba42677-2310-4fc5-9ac3-588e4acfee1b.png" width="600" />

5) Make sure that Android Build Support is checked
6) Expand the dropdown under Android Build Support
7) Ensure that Android SDK & NDK Tools and OpenJDK are checked
8) Install these if necessary

<img src="https://user-images.githubusercontent.com/69097387/233806425-e8b9f545-78ee-4856-a08a-a4c21e536b1b.png" width="600" />

9) Open the project in the editor
10) Open Build Settings (File->Build Settings...)
11) Under Platform, select Android

<img src="https://user-images.githubusercontent.com/69097387/233806238-46e39f0b-93e2-4c4b-a4d0-0eac02369601.png" width="600" />

12) Click the button on the bottom right of the build window to Switch Platform
13) Click the button on the bottom left of the build window to open Player Settings
14) In the Android tab, go to Other Settings

<img src="https://user-images.githubusercontent.com/69097387/233806486-942c07d7-787a-469b-bf29-6882c7b950a4.png" width="600" />

15) Ensure the Minimum API Level is set to Android 7.0 'Nougat' (API Level 24)
16) Ensure the Target API Level is set to Automatic (highest installed)
17) Close Other Settings and open Publishing Settings
18) Ensure the custom keystore is set to the path: ProjectSettings/pointvr.keystore
19) Enter the password (it is pinned in the #vr-prod-general channel on our discord)
20) Ensure the project key alias is set to pointvr
21) Enter the password again (same one)

<img src="(https://user-images.githubusercontent.com/69097387/233806599-953aad69-3968-488b-810d-bc2da662bdd5.png" width="600" />

22) In the project settings (Edit->Project Settings...), open the XR Plug-In Management menu
23) In the Android tab, ensure that Oculus is enabled

<img src="https://user-images.githubusercontent.com/69097387/233806655-5959ce81-6ad5-4ffb-a9d8-a334c15a5ed8.png" width="600" />

24) Reopen the build settings
25) Set the Run Device to All compatible devices
26) Select Build
27) Ensure that you are placing your build in the Builds folder of the project folder

Side Note: The Product Name in the Player Settings Menu sets the name of the app you will see inside the headset.
<img src="https://github.com/POINT-VR/POINT-VR-Chapter-1/assets/76478185/75e375bf-6d8f-44dd-9661-690bab870eb2" height="300" />
<img src="https://github.com/POINT-VR/POINT-VR-Chapter-1/assets/76478185/82efe57a-ba0f-4111-b71d-cbafa3bc423f" height="300" />