IN PROGRESS - Draft 12.5.2022

Refer to the diagram here for general interoperability: 

>Class diagram
![unity objective frame2 drawio](https://user-images.githubusercontent.com/56270335/205755929-af2ffa01-427e-4e93-82fc-00e82fad3f01.png)


>GUI Mockup
![image](https://user-images.githubusercontent.com/56270335/205756177-3f6c31ed-4f64-4582-b234-98e13249c624.png)

The Objective Tree is a solution to crafting objectives within the nursing sim. Logical operators and variables are used to build logical trees that can recurse and have both very diverse use cases and meaningful feedback in a report.

Unity Objective Tree Editor GUI:
The GUI is made using the Unity UIElements system; A base system is already installed called the **Behavior Tree** that has a sample implementation of how data is instantiated and saved, and is a jumping-off point for retooling into our own system.

All data is stored as a discrete Scriptable Object - this is exactly how the Behavior Tree works. The behavior tree has nodes with 'children' nodes, each are a Scriptable Object that has data that persists across restarts. When the tree enters runtime, it is attached to a 'Tree runner' and bound to a live representation of itself via a clone that can be manipulated and previewed in the editor.


ObjGui Base: 
Base class that all objective tree data extends from.
Has:
ObjectiveTree_RESULT struct // Allows parents to look at the result of a child in a node-agnostic way.
int childNodes // How many children this node has (Sum all children childNodes recursively)
int ChildrenComplete // How many children are considered 'complete'
int ChildrenFailed // How many children are considered 'failed'
List<String> Feedback // Lines of feedback from each node, in top to bottom order. Recursively populated by combining many lists.

ObjGui Socket:
A plain socket for holding a ObjGui Socketable. Socketables use these to have children nodes.
VarSocket / OpSocket : Extended classes that only accept a variable or operator- for future use.

ObjGui Socketable: 
Anything that can be placed in a socket. Primarily variables and operator blocks.

ObjGui Variable:
//todo
// Can have a starting state either random or fixed.
// Variables do not have to be linked to an object and can simply hold data, and if so are called 'Discrete variables'
// Variables related to a world object are 'World object variables' and are evaluated at runtime instead of preemptively.




ObjectiveTree_RESULT struct:
The result struct contains any relevant info a node needs to return when it is evaluated. This applies to the ObjGui Base and every child can override it for custom behavior.

enum STATE = Not_Evaluated | Failure | Success | Incomplete
String Feedback = "String, set by node depending on the state involved. Some nodes set this to empty or none. All feedback is collated into one big feedback report- depending on what each node reports."
double NumericResult = 0.0; // This is used for any node that performs math and is a data channel for variables to communicate. Currently only meant for Variables- not logic blocks. All variables must evaluate to a STATE state.
// For instance, a doubleVariable object has two single variables that have numeric values- a less than/greater than is used to evaluate to Failure or Success.
// Furthermore, a singleVariable object can compare directly to a constant in the inspector.



> Unity primitives
OObj Base: 
Objective objects that exist in worldspace. These are detected by the Objective tree management singleton OR by the Unity Editor ObjTree GUI to recognize, register and display objects in the world that have variables. 
These OObj Base scripts are attached to GameObjects and configured in the unity inspector; their variables and presence should be detected automatically by the Unity Editor ObjTree GUI when in the world.

OObj World: 
Objective objects that exist in the world from the beginning of the sim and are pivotal to the simulation- No more will be created during runtime. This applies to the outgoing cart, the patient itself, and other equipment like heart rate monitors. Variables that these objects register their variables during editor time (Either by class extension or in the Unity Inspector) and can have their variables dragged/dropped in the GUI Editor for use.

OObj Instance:
Objective objects that are summoned/destroyed during runtime. Think medication or temporary objects. They exist to give information to OObj World objects via some context, and as such, aren't planned to be revealed in the editor the same way OObj World objects are. OObj World objects however, can detect the presence of these and update their own variables accordingly (Like putting 3 pills on the cart, or placing medication on a patient.)






> Manager singleton

> GUI
> In-game
>> Editor
>> In-game instance



[GUI Implementation]



[Showcase of drag-drop behavior]
