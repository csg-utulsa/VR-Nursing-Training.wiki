To pass on a project to others, it is important that everyone knows where each type of file will be in the project folder structure. Please follow standards expected of you throughout other projects in the CSG curriculum:

-THE MAIN FOLDERS-

These folders should be found directly in (project)/Assets.

Prefabs: Contains all prefabs used in scenes throughout the project and nothing else.

Materials: Contains all materials (and textures) used on objects throughout the project. You may want to take time to delete deprecated or unused materials. (may have a subfolder for textures)

Scenes: Contains all scenes used in the project. Build order is different and MUST BE CORRECT IN BUILD SETTINGS BEFORE BUILDING. Unused scenes can be kept here for future updating even if they are not built.

Audio: Contains all audio assets used throughout the project. (contains separate subfolders for music and sfx)

Models: Contains special models (not shapes directly creatable in the scene view) used throughout the project.

Scripts: Contains all scripts used for object behavior in the project. (may have a subfolder for manager scripts and other appropriate categories as needed)

UI: Contains any UI elements that need storage outside each scene hierarchy.

Managers: Contains manager objects that need to be placed in various different scenes.

-SCENE HIERARCHY FOLDERS-

This project requires a special version of hierarchy folders written by Professor Akram and importable from https://github.com/ProfessorAkram/SimpleUnityHierarchyFolder.git. Hierarchy folders should be named in ALL CAPS and colors should be assigned according to the contents:

CAMERA/XR: Silver (contains the main camera and/or any XR player components)

LIGHTING: Yellow (contains all lights in the scene)

ENVIRONMENT: Green (contains the objects that make up the environment in the level)

INTERACTABLES: Red (contains objects the player can interact with)

UI: Blue (contains all UI elements)

MANAGERS: ORANGE

-UNREAL ENGINE FILE NAME CONVENTIONS-

To be written later