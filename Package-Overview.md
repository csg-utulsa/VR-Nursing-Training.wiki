This page is on the packages used, how we implemented them, and how they work together.

# **Packages**
XR Core Utilities

XR Hands

XR Interaction Toolkit

XR Legacy Input Helpers

XR Plugin Management

Starter Assets - FirstPerson

Hierarchy Folders

TTS (https://huggingface.co/unity/inference-engine-jets-text-to-speech)

While there are other packages in the project, most are built in and not relevant.


# **Player Objects**
There are two different player objects in the scenes: An XR player and a Keyboard Player. Each is a heirarchy folder prefabs, set to be inactive. The Input Manager object (which should be in every playable scene) should have references to both of them, and depending on how the player is meant to interact with the environment, will set one of the two active.

# **Interactable Objects**
All objects meant for the player to pick up must have the following Components: Collider (Box is Prefered), RigidBody, and XR Grab Interactable. Along with these, they must be set to the Interactable layer.

# **How the Keyboard Player Interacts**
The Keyboard Player works by having a large invisible collider object in front of it, with the Camera as its parent, which can pick up items with its XR Direct Interactor component.

# **Setting Up TTS**

Important note: The RunningJets script had a change made to it for it to run on Windows. On line 73, it originally had a line that read: "string[] words = phonemeAsset.text.Split("\r\n");", which we changed to "string[] words = phonemeAsset.text.Split("\n");". Removing the "\r" allowed the program to read properly.

# **Setting Up STT**

We got our API Key with Hugging Face with a profile owned by Daniel Germond and he cannot give it out without getting the key removed so please do not mess with the program keys without having a backup plan.

# **Setting UP AI Chatbot**

Stuff will be copied here soon.