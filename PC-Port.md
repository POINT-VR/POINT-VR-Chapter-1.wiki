This will be a guide on how you can test any new features on your local set-up without a VR headset, using the current PC Port.

> [!IMPORTANT] 
> You should still test these features on a headset before merging to `develop`. This guide is primarily meant for preliminary testing before pushing your commit.

The PC Port is current still in development; if you notice any bugs, please join the [Discord](https://discord.gg/DQt9pwcUAc) and write down the steps to reproduce the bug in #testing or in the "PC Port" thread in #action-items.

1. [PC Port Set-Up](#pc-port-set-up)
2. [Running the PC Port](#running-the-pc-port)
    1. [Editor](#editor)
    2. [PC](#pc)
3. [Controls](#controls)

# PC Port Set-Up

1. On GitHub Desktop, switch to the `pc-port` branch.

> [!NOTE] 
> `pc-port` will eventually be merged into `develop` once development is complete; in the meantime, it is on its own branch but can still be used for local testing.

<img src="https://github.com/user-attachments/assets/1d9592ad-ed4e-45b3-bbbd-38e9827f3b36" width="800">

&nbsp;

2. Go to Branch → New branch... and create a new branch based on `pc-port` (_not_ `develop`).

<img src="https://github.com/user-attachments/assets/b74c2116-3270-4885-a10e-0440c124c5b6" width="600">

&nbsp;

3. Open Unity Hub and the POINT-VR-Chapter-1 project as usual.

# Running the PC Port

> [!NOTE] 
> The PC port relies on mapping existing inputs from VR controllers to keyboard and mouse. Therefore, if the feature you are developing requires modifying the [`Controls.inputactions`](https://github.com/POINT-VR/POINT-VR-Chapter-1/blob/develop/POINT-VR-Chapter-1/Assets/POINT/InputAssets/Controls.inputactions) file, PC port may not work. If so, testing on a physical headset will likely be required. Afterwards, please post in the "PC Port" thread on Discord so that one of the developers can work on adding the new mapping to the PC port.

## Editor

1. From the scene that you are testing, press the Play button. You can now test the simulation using the [PC Port controls](#controls)!

<img src="https://github.com/user-attachments/assets/c9c8247d-4759-463b-8111-06a354d93bb9" width="800">

&nbsp;

> [!NOTE]
> When running in the editor, the cursor will be visible; this is not the case when the application is properly built and run on a PC.

## PC

1. Go to File → Build Settings... and switch the platform to "PC, Mac & Linux Standalone". Press "Build" and select the `Builds/PC_Port_Builds` folder.

<img src="https://github.com/user-attachments/assets/024d7500-6b36-4e7b-b6ff-800e51b2594b" width="600">

&nbsp;

2. Once the build files have been generated, in your File Manager, go to `Builds/PC_Port_Builds/` and click on `Einstein's Spacetime`. The PC port should run now as an application for testing!

> [!WARNING]
> For now, please avoid committing any files that have been modified/generated from the building of the PC port, unless otherwise asked to.

# Controls

<img src="https://github.com/user-attachments/assets/8bc328c7-967f-4eed-9ad9-a9ab2d3f0d00" width="800">

- Move: WASD
- Teleport + Interact: Left click
- Grab: Right click (Hold)
- Push: R
- Pull: F
- Pause: Esc
- Look around: Mouse
