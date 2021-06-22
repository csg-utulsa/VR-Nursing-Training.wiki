<sub>_Prepared by Logan Patrick_</sub>

The objective system uses nested objectives to allow for the dynamic problem solving involved with the simulations, while also being flexible enough to easily develop new simulations when the need arises. This can likely be GUI based or done through handmade script files read by the game during runtime. 

An objective criteria for a simulation can be any **_Completable_** object: A single step, a step node (Multiple steps), or another objective tree. 

There will be a Root object to which all other completable objects are bound to, that determines when a simulation is succesful. This root object can be polled to trigger events in the world, such as allowing travel to other rooms, or getting feedback from a patient. 

An **Objective Tree** contains groups of objectives in discrete steps (Step 1, Step 2, etc). Think of it as a container for other objectives. Each step can have one or more **Objective Nodes**. If there are more than 1 **Objective nodes **in a step, then there are more than one way to complete it. 

An** Objective Node** is a group of 1 or more** Objective Events**. Simply put, this states everything that needs to be done before moving on to the next step. 

An **Objective Event **contains the name, criteria, action required, significance and other relevant data pertaining to an action, and if it is complete or not. 

![Objective Tree](https://github.com/csg-utulsa/VR-Nursing-Training/blob/main/doc-imgs/obj-tree-1.png)
![Objective Tree](https://github.com/csg-utulsa/VR-Nursing-Training/blob/main/doc-imgs/obj-tree-2.png)