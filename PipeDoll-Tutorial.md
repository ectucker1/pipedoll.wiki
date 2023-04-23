# PipeDoll Usage Tutorial

This tutorial will teach you how to create a simple character animation using PipeDoll. It assumes some basic familarity with Godot's 2D editor; see [Godot's documentation](https://docs.godotengine.org/en/stable/getting_started/introduction/first_look_at_the_editor.html) to get started with the editor.

System requirements:
- Windows x64
- Godot 4.0
- Webcam

## 1 - Installation

PipeDoll includes both a [Godot Extension](https://docs.godotengine.org/en/stable/tutorials/scripting/gdextension/what_is_gdextension.html) and a plugin. They can both be installed together by just copying the project files.

1. Download the latest PipeDoll release from https://github.com/ectucker1/pipedoll/releases.
2. Extract the downloaded PipeDoll.v1.0.0.zip file.
3. Copy the contents of the folder to the root of your Godot project. `mediapipe_models` and `mediapipe_graphs` should be in the project root, while `pipedoll` should be in the `addons` folder.
4. Enable the `PipeDoll` plugin in your Project Settings.

## 2 - Rigging a Character

Rigs use Godot’s built-in Skeleton2D and Bone2D nodes. New properties have been added to Bone2D to specify which pose landmarks the bone should track. The bone will be rotated such that it would point from the average position of all start landmarks to the average position of all target landmarks.

1. Create a new 2D scene.
2. Add a Skeleton2D node.
3. Add a Bone2D node under the Skeleton2D node. Rename it to Chest.
4. Select the Chest node. In the inspector, add two landmarks under **Start Landmark** and **Target Landmark**. Set the Start Landmarks to “23 – Left Hip” and “24 – Right Hip”. Set the target landmarks to 9 – Mouth Left and 10 – Mouth Right.
 
![chestlandmarks](https://user-images.githubusercontent.com/5590068/233860188-6739c238-ac6c-46e0-a82c-f74287f225dc.png)

5. Add a Bone2D node under the Chest node. Rename it to Head.
6. Reposition the Head node to be above the Chest node. This sets the length of the Chest bone.
7. Set the **Start Landmarks** on the Head to “11 – Left Shoulder” and “12 – Right Shoulder”. Set the **Target Landmarks** to “7 – Left Ear” and “8 – Right Ear”.
8. Add a Bone2D node under the Head node. Rename it to End.
9. Reposition the End node to be above the Head node. This sets the length of the Head bone.
10. Add a Bone2D node under the Root node. Rename it to LeftLeg.
11. Set the **Start Landmarks** on the Left Leg to “23 – Left Hip” and “24 – Right Hip.” Set the **Target Landmarks** to “25 – Left Knee.”
12. Add a Bone2D node under the LeftLeg. Rename it to LeftLegLower.
13. Reposition the LeftLegLower node to below and to the left of the LeftLeg. This sets the length of the LeftLeg.
14. Set the **Start Landmarks** on the LeftLeg to “25 – Left Knee.” Set the **Target Landmarks** to “27 – Left Ankle.”
15. Add a Bone2D node under LeftLegLower. Rename it to End.
16. Reposition the End node below and to the left of LeftLegLower. This sets the length of LeftLegLower.
17. Repeat steps 10-16 to add the RightLeg and RightLegLower nodes, using the right-hand versions of landmarks.
18. Repeat steps 10-16 to add the LeftArm and LeftArmLower nodes. Use “11 – Left Shoulder” as the **Start Landmark** for LeftArm. Use “13 – Left Elbow” as the **Target Landmark**. Use “13 – Left Elbow” as the **Start Landmark** for LeftArmLower and “15 – Left Wrist” as the **Target Landmark**.
19. Repeat Step 18 to add the RightArm and RightArmLower nodes, using the right-hand versions of landmarks.
20. Select the Skeleton2D node and press the **Skeleton2D -> Overwrite Rest Pose** button on the toolbar.
21. Hide all your End nodes.

Your completed rig hierarchy should look like:
 
![righierarchy](https://user-images.githubusercontent.com/5590068/233860190-e0fae69d-bea1-4b10-9a03-0c74749889f1.png)

The rig should look like this in the editor:

![rigbones](https://user-images.githubusercontent.com/5590068/233860192-e2889ed4-73cd-42c2-8637-70710c44139b.png)

## 3 - Recording Motion Data

Recorded motion data is saved to a `.res` file and is independent of your rig.

1. Open the **Motion Capture** tab in the bottom dock.
2. Press the **Arm** button. After several seconds, a window should pop up which shows your webcam with pose landmarks overlayed.
3. Press the **Start** button.
4. Perform whatever action in front of the camera.
5. Press the **Stop** button. A `.res` file should be saved as specified.

![recordingmenu](https://user-images.githubusercontent.com/5590068/233860204-39f30b25-f9b5-4df1-8ca2-76f1c954879f.png)

## 4 - Baking an Animation

Baking loads your recorded motion data and applies it to your rig.

1. Add an AnimationPlayer node to the scene with your rig.
2. Open the **Motion Capture** tab in the bottom dock.
3. Drag your recording file to the Input Path line.
4. Drag the root node of your rig to the Rig line.
5. Drag your AnimationPlayer to the Anim Player line.
6. Press the **Bake** button.
7. Select your AnimationPlayer. It should have a new animation under the Recordings group.

Your final animation may looks something like this:

![wavinghands](https://user-images.githubusercontent.com/5590068/233860044-cd4ed29b-1ddc-4edd-8125-4bb55fa5ced7.gif)

## Additional Notes

- You can delete all the DLLs, models, and other components of PipeDoll before publishing your game – they’re not required to playback the animations in game.
- This tutorial focused on a humanoid rig, but there's nothing restricting you to that. Rig something else up to your landmarks and see what you can make!
- Available landmarks can be seen in the graphic below, from [MediaPipe docs](https://github.com/google/mediapipe/blob/master/docs/solutions/pose.md).

![landmarks](https://user-images.githubusercontent.com/5590068/233860702-ebb135a8-a497-4df9-9921-5a1fc104ef80.png)

