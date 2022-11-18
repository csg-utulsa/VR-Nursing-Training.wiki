## Exit Document Fall 2022

A goal to consider for the next semester is that we have smaller tasks with tighter deadlines; for instance, preparing a model, writing some base code or finalizing some changes every 2-3 days. This requires breaking down our goals and creating sub-tasks that are easily achievable.
With this in mind, this list was created with the current known tasks for the next semester's team to take a hold on.





A list of tasks that still need to be done, for the Spring 2023 semester.
* General polish
* * Room textures (Wall, floor, etc)
* * New crosshair graphic
* * Pretty-ify the feedback page
* * Place sharpie in the room at the start of the sim
* * Water particles on sink instead of standing water
* * Lighting models / light baking
* * (May not be possible) Pop up to select VR preference
* * Sound setting in main menu
* * Update credits board with new teammates

* Deliverable targets
* * Polished VR interaction demo for nursing team to gather data with (Focus on the interactions of nursing students and the VR Interface, simply gathering medicine.)
* * Future room planning and room blockouts

* Far future tasks
* * Menu list of missions to perform/choose from
* * Ability to export final reports as they are generated to be sent to students 

* Models
* * New cabinet/drawer models 
* * New medcart model (With correct scaling and properly formed physics
* * Soap dispenser model
* * New sink model with functioning handle
* * Curtain for room 2

* Existing event system
* * Liquid trigger calls checkMedicine for other medication types (Clean objectives)

* Medicine system retool
* * Verify compatibility with existing medicine constructs
* * * New medicine doesn't work with the medcart
* * Ability to administer to a patient

* Tray to eject medicine from containers
* * Tray model/graphic
* * Trigger to sense medicine collisions/presence
* * Reliable and easily understood behavior to eject medicine from containers in VR or 3D modes
* * * Possible model/graphic to accommodate this

* Speech system
* * Retool to use a different interface
* * Possible standardization with other buttons/interfaces

* Tutorial retool
* * Design on paper (Consider teaching VR as well as general sim-isms)
* * Block out map
* * Introduce functional elements
* * 3D Space text interface (Better subtitles)
* * Potential introduction of speech interface
* * Speech as well as text popups (Following button to repeat guidance)
* * Test and refine, consider player guidance
* * Polish

* Objective tree system
* * Design/rule document for design
* * * Rough outline
* * * Final touches
* * GUI Art
* * * Rough draft
* * * Separate exports
* * * Final touches/mockups
* * GUI Socket framework/data structure
* * * Ensure objects can be dragged by mouse
* * * Re-parent socket children to their parent when placed and can still be moved
* * * Ensure children/parent structure can be saved into a tangible data structure
* * Prototype objective GUI
* * Objective tree engine
* * * Object sensing/recognition in-scene and in-editor
* * * GUI Object list population
* * * Logical block modifiers (Show up in inspector: Name, success message, failure message, can be skipped, etc)
* * * Step operator
* * * Logical operator blocks (AND, OR, NOT, THEN)
* * * Object ability to announce itself and its variables to the objective system (Standard in-code language/base classes)
* * * Objective system recognizes variables and allows comparisons/drag-drop into objective editor
* * * Objective system can have it's own variables (Must extend same base class as object variables)
* * Augments
* * * Global augment engine (Global tasks that objectives interact with)
* * * Timer augment
* * * Strike-system augment
