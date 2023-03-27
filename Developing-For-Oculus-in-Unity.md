# Developing Oculus in Unity
## Developer Mode
Download the Oculus App to your phone

1. Log into the app with an Oculus Developer Account
2. Approve Location and bluetooth permissions for the app 
3. (this is necessary for the app to connect to your oculus)
4. Select “Connect New Device” and enter the 5 digit code for your headset
5. If no code pops up in the headset, it can be found in the about section of the headset’s settings
6. Once the headset is connected to the app, open the headset’s settings on the oculus app
7. Go to Other Settings, then activate developer Mode
8. If you did not log into the app with a developer account, you will be prompted to register for a developer certificate at this point
9. The Oculus should now be in developer mode

## Installing Unity
When installing the version of Unity you are using for this project, make sure to Include Android Build Support Along with OpenJDK and Android SDK & NDK Tools. These are required to make Android builds of the project
 
## Installing Android Tools Manually
If you are using an older version of unity that does not let you install Android tools as a module then the tools for this can be found by downloading Android Studio.
Once Android Studio is installed, go to File->Settings->SDK Manager
Install the following plugins
* Android 4.4
* Android 7.1
* SDK Tools
* SDK - Platform Tools
## Project Setup
Setting up the project to work with Oculus VR will vary drastically based on which version of Unity you are using. This tutorial will use Unity 2021.3.10f1. 
### VR Template
If you are starting from the VR Template, these are the steps to get it working with Oculus
1. Follow the Start Up instructions that appear when first opening the project
2. Go to Edit->Project Settings-> XR Plug-in Management
3. Uncheck OpenXR and check Oculus
4. Click on the Android Symbol, then check Oculus for that Tab as well
5. This Project comes with a scene already set up for VR development
6. Existing in the scene already are a Directional Light to light the scene, a Plane to act as the floor, a XRPlatformControllerSetup which helps initialize the left and right controllers, and an XR Rig which acts as the player
7. The XR Rig comes with a main camera that has a tracked pose driver, this will follow the head movements of the player. It also has left and right controller objects that will track the player’s hands. By default the camera is offset around 1.3 meters from the floor

### 3D Project
If you are starting from a basic 3D project, these are the steps to get it working with Oculus
1. Download the appropriate packages and plugins
2. Open the package manager window
3. Change the displayed packages from In Project to Unity Registry
4. Search for VR
5. Install the VR feature set
6. Restart the Editor
7. Search for XR
8. Make sure the XR Plugin Management Package is installed
9. Install the XR Interaction Toolkit along with the Started Assets and XR Device Simulator Samples
10. All necessary plugins should now be installed
11. Set up the XR Project Settings
12. Go to Edit->Project Settings-> XR Plug-in Management
13. Uncheck OpenXR and check Oculus
14. Click on the Android Symbol, then check Oculus for that Tab as well
15. Create an XR rig in the scene
16. Add a plane to the scene for the player to stand on
17. Create an XR Origin
18. Right click on the hierarchy to open the create object menu
19. Go to XR->XR Origin (It is up to you if you are using an action based system or not)
20. This should create an XR Origin object that has a camera offset as well as objects for tracking the left/right controllers
21. If you chose to create an XR origin that was not device or action based, it will have a camera but no controller objects
22. A Device based origin should now be ready to go. For an Action based Origin, you must set up the appropriate actions and assign them to the controllers before you are able to move in the scene
## Connecting with Play Mode
In order to quickly develop with the Oculus headset, it is important to be able to play the game through the headset in the play mode of the editor. These are the steps needed to set that up
1. Download the Oculus Link app to your PC
2. Go the this [link ](https://www.meta.com/quest/setup/?utm_source=www.meta.com&utm_medium=dollyredirect)and scroll down to Download Software under Air Link and Link Cable
3. Install the oculus app
4. Connect to your oculus headset either through Air Link or a Link Cable
5. Put on the headset and activate the link
6. You should now be presented with a new interface where you can activate Unity Play mode
7. If the Oculus is not appearing as a link option
8. Try restarting the app and/or the oculus
9. Make sure the cable is properly connected to a USB 3.0 slot on the computer (for cable link)
## Building
1. Go to File->Build Settings
2. Add the scenes you desire to have in the build to the “Scenes In Build” section
3. This can either be done by dragging a scene from the Project window or by using the “Add Open Scenes” button
4. In the “Platform” Section, Select Android
5. Change Texture Compression to “ASTC”
6. Click the “Switch Platform” button in the bottom right
## Deploying with SideQuest
Sidequest is a 3rd party app that allows side loading APK builds onto the Oculus. This is the fastest way to get a build onto the oculus without having to apply for a spot on the oculus store.
1. Make sure your account has a developer credential from meta
2. If not, go to developer.oculus.com/sign-up/ and select create organization
3. Make sure the developer account is connected to the oculus through the oculus phone app
4. Go to settings->More Settings then activate developer mode
5. Connect a cable from the headset to your computer.
6. Allow USB Debugging, it is beneficial to select “Always Allow from this Computer” to speed up future development
7. Click on the box with a down arrow to install an APK to the device
8. Find the desired build you want to deploy in your file system and select it
9. Put on your oculus app and open the library
10. Select the menu in the top right and click Unknown Apps
11. The sideloaded application should be listed to click on and play