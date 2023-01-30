This will be a (to-be-reviewed) guide on how you can test any new features on your personal set-up without a VR headset.
> Note: It is still important to test these features on a headset before merging to `develop`. This guide is primarily meant for preliminary testing before pushing your commit.

tl;dr: Create a temporary script attached to a temporary GameObject that simulates VR control input using your keyboard / mouse instead.
# 1. Basic Set-up
1. In your scene, create a new Empty GameObject. Preferably, name it something that will remind you to delete it later on post-testing (e.g. "ToDelete").

![Unity Hierarchy with a GameObject "ToDelete" highlighted](https://user-images.githubusercontent.com/69097387/215580706-f244474a-d41e-4eeb-8e50-81d63efbc5dc.png)

2. In Project View, create a corresponding C# script in the Assets folder.

![Unity Assets Project View with a C# script "ToDelete" highlighted](https://user-images.githubusercontent.com/69097387/215582149-763114e4-93b8-47c6-a6d9-a386b72b4a48.png)

3. Attach the C# script from step 2 to the Empty GameObject from step 1.

![Unity Inspector of ToDelete GameObject with ToDelete.cs script attached as a component](https://user-images.githubusercontent.com/69097387/215583118-f04efa19-58e9-4526-ba62-48f1ea9a49de.png)

# 2. Scripting
Our Unity project uses Unity's (relatively) newer [Input System](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.5/manual/index.html), as opposed to the older Input Manager. In order to write our test script, we will be using the [Direct Workflow](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.5/manual/Workflow-Direct.html) in order to avoid touching the current mappings and actions for the VR controller.

4. In your script's `void Update()`, add conditional statements that check for input based on your keyboard (try to avoid mappings to your mouse since you will be using it later for testing), and add the desired function calls.

![image](https://user-images.githubusercontent.com/69097387/215584686-7a386f60-c48b-4eec-b7e5-5f13349887b7.png)

5. Below the `void Update()` function, add the functions and their relevant body code that you called from their respective scripts, excluding the `InputAction.CallbackContext ctx` parameter where applicable. In this example, since I want to test the grabbing and releasing of a sphere, I copied the following functions from `HandController.cs`.

<img width="574" alt="image" src="https://user-images.githubusercontent.com/69097387/215585467-38f9f638-863e-480e-9dcd-2cf2caa9f65c.png">

<img width="387" alt="image" src="https://user-images.githubusercontent.com/69097387/215585523-6c1f7cd1-c720-4616-8a1d-d2b9e0d6ed60.png">

6. There will very likely be multiple errors due to missing variables. Look for these variables (serialized field or not) and copy them over into the start of your script, as well as any relevant code that pertains to them.

![image](https://user-images.githubusercontent.com/69097387/215586035-cad0d90e-e674-4b77-9a91-c7e4490d6a84.png)

> Remember to change any relevant transforms as well, since this script is attached to a different object (e.g. `handController.transform` in this script instead of just `transform` in the original).

# 3. Unity Editor
7. Back in the Editor, go to the Inspector and fill in any fields that are missing values.

![image](https://user-images.githubusercontent.com/69097387/215586443-d52cc29f-a5e1-475c-bd5b-83c6864003c6.png)

# 4. Testing
8. Enter Play Mode and go to Scene View (as opposed to Game View) to start testing! Now, any obvious button inputs should be enabled (e.g. "P" for Pause, in the below demo video).

9. Should your test(s) involve moving the hand controllers around (e.g. for grabbing, activating of certain UI, etc.), in **Play Mode**, uncheck the hand's `XR Hardware Controller` component, then you will be able to move the hand around like any other object in the scene.
> Do NOT make this permanent since this component is still essential for the scene to work in VR. This temporary unchecking is ONLY for preliminary testing without a headset.

![image](https://user-images.githubusercontent.com/69097387/215587212-560fab7d-f246-404a-af26-ee6029293b46.png)

# 5. Cleaning Up
> IMPORTANT: Please clean up any changes made solely for the purposes of testing (namely, the temporary script and the temporary GameObject) before pushing your commit!

10. After your testing, if your feature requires changing one of the other scripts (e.g. `HandController.cs`), please remember to copy your changes over, since you realize that the current method of testing means that functions from the original script never actually get called due to lack of VR input.

11. Delete the temporary GameObject and C# script and debug / push your commit!

# [Demo Video](https://user-images.githubusercontent.com/69097387/215587807-1ed9fd99-39a4-4f53-ab14-329b7feb6364.mp4)
In this example, the functionality of the pause menu is being tested. Specifically, whether the pause menu will correctly result in a moving sphere stopping, before moving again with its initial momentum upon unpausing, as opposed to any other undefined behavior.