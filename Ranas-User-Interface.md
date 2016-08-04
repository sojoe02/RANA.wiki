#Rana's simulation user interface.

The user interface is split into three different panes

* **[Simulation](#simulation)**. Used setting up the simulation and starting a simulation, and simulation statistics and agent output.
* **[Live View](#live-view)**. Gives a graphical view of active agents and the map as the simulation is run.
* **Advanced**. Allows for more advanced maps to be generated, setting the amount of execution threads and more (this is still very much a work in progress so functionality is still very limited (threading is still disabled).

##Simulation

Rana's simulation control panel allows the user to setup and run a simulation. furthermore it allows for simulation feedback in the form of an event and time overview as well as agent text output in debug or regular mode (agents using the output library).  

[[images/rana_ui_simulation.png | width=640px]]

1. **Event Distribution Precision**. Sets the precision level of event distribution in seconds(should be less than step precision for simulation persistance.
2. **Step Precision**. Defines the precision level of the steps in seconds, default is 1e-3[s] which is 1000 step pr. real-time second.
3. **Runtime**. Simulation runtime in realtime defined in seconds.
4. **Number of agents**. Amount of main agents to load upon simulation initialization (for having multiple types of agent see [[Using a master agent|the-master-agent-example]]).
5. **Agent Path**. Path of the main agent file.
6. **Load Map**. Load an 2 dimensional image and a map file (see [[The 2 dimensional map of Rana|the-map]]).
7. **Generate Map**. Generation of an 'empty' consisting of black pixels (RGB 0,0,0).
8. **Map Scale**. Sets the scale of the map, which is the amount of pixels that each meter covers (see [[Rana's map|the-map]]).
9. **Initialize**. Start simulation initialization, checks whether a map has been defined and the syntax of the main agents (see [[Common errors in Rana|RanaDebug]]). If the previous checks are successfull it loads up the main agents intialization function (see [[Agent modelling introduction|agent-modelling,-introduction]]).
10. **Run**. If the main agent initialization was succesfull this will run the simulation.
11. **Event overview**. Displays the current simulation microstep as well as the amount of both external and internal events (see [[Rana events|RanaEvents]]).
12. **Clear output**. Clears the text output window (see item 15) the output window will not automatically be cleared between each simulation run.
13. **Progress Bar**. The progress bar of the simulation which is defined as "current step"/"total step amount".
14. **Delay**. The amount of microseconds the simulation should pause for between each step, this will slowdown the simulation and enable the user to see inspect the simulation live, under normal circumstances a simulation run would run far too fast for the user to see what is going on.
15. **Simulation text output**. Agents can output html messages to the user interface, these messages will be shown here (see [[Agent API, output|the-rana-api]]).

##Live View

The Live view pane uses the QT graphics scene to render a view of the current state of the simulation. This is only useful if a suitable delay has been set as Rana will run a simulation as fast as the hardware allows. The scene will updated approximately once every (realtime) 50[ms].

[[images/rana_ui_liveview.png | width=640px]]

* **Agents**. Active agents are rendered as small white X with their ID displayed on the lower right. Agents can be placed and rendered outside the map (see agent #1), this is typically the case for utility agents so they will not disrupt the visuals. 
* **Map**. The map in this scene is black with red dots on it (RGB value of 255,0,0). 
* **Zoom**. It is possible to zoom in on a scene by using the provided slide or the mouse wheel.
* **Pan**. The user can pan a zoomed in scene by using the left mouse button.
* **Disable Agents**. The user can disable the displaying of agents.


