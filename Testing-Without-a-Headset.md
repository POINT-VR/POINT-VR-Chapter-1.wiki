This will be a guide on how you can test any new features on your local set-up without a VR headset.
> Note: It is still important to test these features on a headset before merging to `develop`. This guide is primarily meant for preliminary testing before pushing your commit.

tl;dr: Create a *temporary* new Control Scheme under Input Actions to map certain keys to corresponding inputs on the Oculus controller

# Input System Set-Up

1. Navigate to `Assets -> POINT -> InputAssets` and double-click `Controls.inputactions`.

<img src="https://user-images.githubusercontent.com/69097387/233844227-10cb18e9-0552-4296-b0b2-01ab239e995b.png" width="80%">

2. At the top left corner of the Input Actions window, select `All Control Schemes`, then select `Add Control Scheme...`

<img src="https://user-images.githubusercontent.com/69097387/233844540-b9e22548-9881-461d-9656-de896ac6da1e.png" width="80%">

3. Name the new Control Scheme `Keyboard`, and add the `Keyboard` controller to the list of devices. If you plan on using a game controller for testing, a similar procedure should apply (though it has not been tested).

<img src="https://user-images.githubusercontent.com/69097387/233844719-b60e9f95-78ed-4d7c-a34f-13e1c40da7b2.png">

4. For all actions (*except* Position and Rotation), create new key bindings.

> If the control type is `Vector2`, select `Add 2D Vector Composite`, then follow the below steps for assigning keys to button inputs (for Vector2, treat "Up", "Down", "Left", "Right" as buttons).

> If the control type is `Button`, select `Add Binding`, then select the corresponding key to the `Path`.

<img src="https://user-images.githubusercontent.com/69097387/233863382-3e1ab749-3abd-46f7-a0af-020507b8388c.png" width="80%">
<img src="https://user-images.githubusercontent.com/69097387/233863360-6cd8c92e-a156-4b51-ae2b-0dc9fedabb00.png" width="80%">
<img src="https://user-images.githubusercontent.com/69097387/233863778-6770bbba-c53b-4715-b00b-fd3030855c25.png" width="80%">

5. Once all bindings have been added, select `Save Asset` on the top bar.

<img src="https://user-images.githubusercontent.com/69097387/233863990-0aac8a6b-1c2d-41fa-97d6-90265129b097.png" width="80%">

# Testing

Now, you can enter Play Mode in the Unity Editor. Several tips:
- You can set up "split screen" between `Scene` and `Game` so you can move the Player and hand controllers around for local testing.

<img src="https://user-images.githubusercontent.com/69097387/233864432-68cf97a7-fb14-437d-90ea-9f2d7a1c891c.png" width="80%">

- In **Play Mode** (so that changes are not permanent), you have to disable the `Hand Controller` script component in the `PlayerBase -> Player (Clone) -> LeftHand -> Hand_L` and `PlayerBase -> Player (Clone) -> RightHand -> Hand_R` GameObjects before you can move them around (as you would do in Scene View) to simulate hand movement.

# Cleaning Up

Remember to **discard** all your changes to the Input System (they should show up as `POINT-VR-Chapter-1\Assets\POINT\InputAssets\Controls.inputactions` in GitHub Desktop) *before* committing your changes; remember that these changes were temporary and for local testing only!