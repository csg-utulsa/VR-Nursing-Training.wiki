<sub>_Prepared by Logan Patrick_</sub>

On either Kb/M or VR, interacting with the world uses 1 (Keyboard/Mouse) or 2 (VR Hand controllers) “**Interactor**” objects. 

An **Interactor** saves a point in space in front of the camera or in the users hand. That position is used to hold items when they are “held.” The **Interactor** objects are also responsible for triggering effects when items are “used,” for picking up objects when they are needed, or to trigger buttons or effects in the world. 
 
On Keyboard and Mouse, the **Interactor** casts a line from the user camera to a point in the middle of the screen, allowing the user to “pick up” and “use” objects in the scene by looking at them. 
Additionally, this can work in either first-person style or in screenspace, by either unlocking the mouse from the center of the screen and checking where the mouse is pointing (Like a point-and-click adventure game), or by spinning the camera to aim the cursor (like in a traditional FPS game). 

On VR, There are **2 interactors**: One for each hand. They instead search in a radius around each hand to look for objects to interact with- either enabling picking up or using objects when they are within the interactor’s area of influence. Haptic feedback can help show when an interaction is possible. 

**Picking up** an object moves the object to the Interactor’s hold position, and **dropping it** places it on the nearest surface or returns it to where it can possibly rest within reach. 

**Using **an object can be one of two scenarios: 
**Pushing a button** is a one-time interaction that can turn a machine on, trigger an event, make a request to the patient, or other similar things. 
**Using a handheld tool**. These require the item to be **held** in your hand before the action can be performed. 

![Control Layout](https://github.com/csg-utulsa/VR-Nursing-Training/blob/main/doc-imgs/conntrol-layout.png)