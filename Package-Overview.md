This page is on the packages used, how we implemented them, and how they work together.

# **Packages**:
XR Core Utilities
XR Hands
XR Interaction Toolkit
XR Legacy Input Helpers
XR Plugin Management
Starter Assets - FirstPerson
Hierarchy

While there are other packages in the project, most are built in and not relevant.


# **Player Objects**
There are two different player objects in the scenes: An XR player and a Keyboard Player. Each is a heirarchy folder prefabs, set to be inactive. The Input Manager object (which should be in every playable scene) should have references to both of them, and depending on how the player is meant to interact with the environment, will set one of the two active.

# **Interactable Objects **
All objects meant for the player to pick up must have the following Components: Collider (Box is Prefered), RigidBody, and XR Grab Interactable. Along with these, they must be set to the Interactable layer.

# **How the Keyboard Player Interacts**
The Keyboard Player works by having a large invisible collider object in front of it, with the Camera as its parent, which can pick up items with its XR Direct Interactor component.