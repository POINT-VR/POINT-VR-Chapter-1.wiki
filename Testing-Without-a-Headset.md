This will be a guide on how you can test any new features on your local set-up without a VR headset.
> Note: It is still important to test these features on a headset before merging to `develop`. This guide is primarily meant for preliminary testing before pushing your commit.

tl;dr: Create a *temporary* new Control Scheme under Input Actions to map certain keys to corresponding inputs on the Oculus controller
1. Navigate to `Assets -> POINT -> InputAssets` and double-click `Controls.inputactions`.

<img src="https://user-images.githubusercontent.com/69097387/233844227-10cb18e9-0552-4296-b0b2-01ab239e995b.png" width="80%">

2. At the top left corner of the Input Actions window, select `All Control Schemes`, then select `Add Control Scheme...`

<img src="https://user-images.githubusercontent.com/69097387/233844540-b9e22548-9881-461d-9656-de896ac6da1e.png" width="80%">

3. Name the new Control Scheme `Keyboard`, and add the `Keyboard` controller to the list of devices. If you plan on using a game controller for testing, a similar procedure should apply (though it has not been tested).

<img src="https://user-images.githubusercontent.com/69097387/233844719-b60e9f95-78ed-4d7c-a34f-13e1c40da7b2.png">

4. For all actions (*except* Position and Rotation), create new key bindings.
> If the control type is `Vector2`, select `Add 2D Vector Composite`, then follow the below steps for assigning keys to button inputs (for Vector2, treat "Up", "Down", "Left", "Right" as buttons).

## To be continued