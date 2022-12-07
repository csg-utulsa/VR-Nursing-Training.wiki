IN PROGRESS - Draft 12.6.2022

Refer to the diagram here for general interoperability: 

>Class diagram
![unity objective frame2 drawio](https://user-images.githubusercontent.com/56270335/205755929-af2ffa01-427e-4e93-82fc-00e82fad3f01.png)

***

>GUI Mockup
![image](https://user-images.githubusercontent.com/56270335/205756177-3f6c31ed-4f64-4582-b234-98e13249c624.png)

The Objective Tree is a solution to crafting objectives within the nursing sim. Logical operators and variables are used to build logical trees that can recurse and have both very diverse use cases and meaningful feedback in a report.

***

>Unity Objective Tree Editor GUI:

The GUI is made using the Unity UIElements system; A base system is already installed called the **Behavior Tree** that has a sample implementation of how data is instantiated and saved, and is a jumping-off point for retooling into our own system.

All data is stored as a discrete Scriptable Object that itself contains Scriptable Object instances for each class - this is exactly how the Behavior Tree works. The behavior tree has nodes with 'children' nodes, each are a Scriptable Object that has data that persists across restarts. When the tree enters runtime, it is attached to a 'Tree runner' and bound to a live representation of itself via a clone that can be manipulated and previewed in the editor.

***


**ObjGui Base:**
Base class that all objective tree data extends from.
Has:
ObjectiveTree_RESULT struct // Allows parents to look at the result of a child in a node-agnostic way.

int childNodes // How many children this node has (Sum all children childNodes recursively)

int ChildrenComplete // How many children are considered 'complete'

int ChildrenFailed // How many children are considered 'failed'

List<String> Feedback // Lines of feedback from each node, in top to bottom order. Recursively populated by combining many lists.

bool skippable = False; // If true, a failure/non-evaluation of this node does not mean a STEP block must wait for it.

bool required = False; // If true, a STEP block must wait for this to succeed. Accompanied with a GUI flare to the left of it.

bool canBeCompletedEarly = False; // Evaluation can be run on this node specifically before it is reached.

List<AugmentAction> augmentActions; // A list of actions to perform on an augment and when.

List<UnityEvent> OnSucceed; 

List<UnityEvent> OnFail; // These lists run unity behaviors when states are evaluated to one of these states.

Functions:
ObjectiveTree_RESULT evaluate(); // Evaluate the state of itself, or it's children. Logic blocks perform their logic on their children. Variables return their result.

void GUIRefresh(); // Run this when the state of the tree changes; causes internal lists to refresh and rebuild themselves.

void Reset(); // Set self and all children to Unevaluated. Used during start or end of sim.


***


**ObjGui Socket:**
A plain socket for holding a ObjGui Socketable. Socketables use these to have children nodes.
VarSocket / OpSocket : Extended classes that only accept a variable or operator- for future use.

**ObjGui Socketable:**
Anything that can be placed in a socket. Primarily variables and operator blocks.

**ObjGui Variable:**

Variables can contain data that's provided from either a GuiWorld

Can have a starting state either random or fixed.

Variables do not have to be linked to an object and can simply hold data, and if so are called 'Discrete variables'

Variables related to a world object are 'World object variables' and are evaluated at runtime instead of preemptively.

***

**ObjGui Operator:** 

The operator block is a logical block that compares two or more sockets then returns the result.
Each operator has one or more sockets, except for NOT, which has one.

TBD: Any operator that has a child that presents a 'Can be skipped' may need to forward this skip status upward- but how far this goes isn't decided yet. Signaling to notify a STEP block of a child that can be skipped.

**STEP:**

The Step block is generally the root of a simulation's logic, but you can have STEP blocks inside STEP blocks for subtasks. It is the most complex logic block.

During evaluation, the Steps are proceeded in numerical order; lowest to highest. The child socket of that step is evaluated, and if it is either SUCCESS, or any steps that prevent it (Incomplete/Failure) have their node marked as 'Can be skipped,' the step is marked SUCCESS, and the current step increases to the next. Each step can have it's own name triggers on being reached, like a nest of operators.

Additionally, during an evaluation pass, a scan of every child can be performed to look for nodes that have their CanBeCompletedEarly boolean true- and to run an evaluation on them.


**AND/THEN:**

The AND block compares two or more nodes top to bottom. If they all evaluate to SUCCESS then the node returns SUCCESS. Otherwise it returns the state of the first non-success node. It evaluates all blocks simultaneously during an evaluation tick.

There is a variation of this block called the THEN block- it only evaluates until it reaches the first non-success block, where it stops evaluating. This is similar to 'Short circuiting' in programming and prevents evaluating blocks further down the line if they aren't needed evaluated, or their triggers aren't meant to run.


**OR:**

The OR block evaluates two or more blocks and returns SUCCESS if any of the blocks evaluates to it. Otherwise it returns INCOMPLETE or FAILURE.


**NOT:**

The NOT block has only one slot, and inverts the SUCCESS or FAILURE state of whatever node is inside it. It can have a setting to 'blank out' any feedback of the node if necessary, so failure text is not passed to the parent.


***

**AugmentAction struct:**
This is a translation struct to perform some action on an augment. 
Allows lists of 'augment actions' to perform their action.
Custom code is required to show this in the inspector.
**As a stopgap, unity events can be used to call discrete functions augments for the time being without this translation layer present. The challenge is getting the augments to be selectable with a dropdown.**

Has:

Augment aug; // What augment to perform an action on.

String action; // What action to perform. Depending on the dragged in augment, it will list the possible options here, such as 'Strike' or 'Start timer'.

***

**Augment:**
An Augment is a workaround for having many variables and logic blocks cause world-changing events and having stateful behavior across the entire sim.
A good example of this is a strike system, where incorrect behavior from any number of nodes adds a strike to a tally, and ends the sim when it is exceeded. Another example is a timer event, where a boolean is given a new state when a certain amount of time is exceeded (Baby starts crying after 90 seconds of a timer starting.)

Logic blocks and variables can each trigger an augment remotely using the AugmentAction struct.

Augments extend a base class that must contain:

String name;

List<String> AugmentOptions; //List of options that can be selected from an AugmentAction.

void InvokeAction(String input) // Invoke an action specified by the string- make it also present in your AugmentOptions so it is available.

Optional (But recommended):

List<UnityEvent> OnFail/OnSucceed/OnTrigger/OnReset; // These do the work in the unity world. For example, adding a strike increments a strike counter, or failing the strike causes the sim to evaluate to FAIL.



***


**ObjectiveTree_RESULT struct:**

The result struct contains any relevant info a node needs to return when it is evaluated. This applies to the ObjGui Base and every child can override it for custom behavior.

enum STATE = Not_Evaluated | Failure | Success | Incomplete

String Feedback = "String, set by node depending on the state involved. Some nodes set this to empty or none. All feedback is collated into one big feedback report- depending on what each node reports."

double NumericResult = 0.0; // This is used for any node that performs math and is a data channel for variables to communicate. Currently only meant for Variables- not logic blocks. All variables must evaluate to a STATE state.

// For instance, a doubleVariable object has two single variables that have numeric values- a less than/greater than is used to evaluate to Failure or Success.

// Furthermore, a singleVariable object can compare directly to a constant in the inspector.


***

***


> Unity primitives

**OObj Base:**
Objective objects that exist in worldspace. These are detected by the Objective tree management singleton OR by the Unity Editor ObjTree GUI to recognize, register and display objects in the world that have variables. 
These OObj Base scripts are attached to GameObjects and configured in the unity inspector; their variables and presence should be detected automatically by the Unity Editor ObjTree GUI when in the world.

**OObj World: **
Objective objects that exist in the world from the beginning of the sim and are pivotal to the simulation- No more will be created during runtime. This applies to the outgoing cart, the patient itself, and other equipment like heart rate monitors. Variables that these objects register their variables during editor time (Either by class extension or in the Unity Inspector) and can have their variables dragged/dropped in the GUI Editor for use.

World ObjectiveObject example: One outgoing cart exists in the world contains three variables that change when medication is placed on it:

![image](https://user-images.githubusercontent.com/56270335/206076604-7643d8e1-a772-4085-b87c-0d8bd0556cd4.png)

Finally, comparisons are made in the logical blocks to determine validity of the conditions the cart provides; if Ibuprofen is the required medication AND 1.5 of Ibuprofen is placed on it.

![image](https://user-images.githubusercontent.com/56270335/206076706-7e5c3a3f-ed1b-4db6-a5ee-a560b31b5e29.png)


**OObj Instance:**
Objective objects that are summoned/destroyed during runtime. Think medication or temporary objects. They exist to give information to OObj World objects via some context, and as such, aren't planned to be revealed in the editor the same way OObj World objects are. OObj World objects however, can detect the presence of these and update their own variables accordingly (Like putting 3 pills on the cart, or placing medication on a patient.)



***




> Manager singleton

The Manager Singleton is a singleton object intended to exist during runtime. It is given a reference to a Objective Tree to evaluate during simulation time. It repeatedly asks the tree to evaluate it's current state, either with an event or on a timer, then allows each augment, event or variable push the simulation along. When the sim is complete, the report is collated and provided to the user.

During Editor time, it scans gameobjects in the scene if they have a OObj World element, and if so, query it for it's variables and make it visible to the editor. How exactly this is done is TBD.

***

***


> Challenges:

**Discrepancies between world saves and Objective tree saves:**
Every save of an Objective Tree links variables that exist in the world (OObj World variables) with their game objects (Unity GameObject). If a new map is loaded that does not have the same game objects, or if multiple gameObjects exist in the world with the same variable listings, how does the Objective Tree manager link them?
**Possible answer:** Bring up a gui explaining a missing prefab, or have the user select between the two or more in worldspace with previews of each- invalidating (Removing the OObj World component) the one that is not selected.

> Drag and drop

When a drag is initiated, all nodes are given a signal to show a blank socket on dragBegin, and remove it if it's empty on dragEnd:

![image](https://user-images.githubusercontent.com/56270335/206083863-6e111422-f1c8-4929-afa1-f967fefe3db3.png)

