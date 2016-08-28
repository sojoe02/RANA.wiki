#Simulation Control Panel

Rana's simulation control panel allows the user to setup and run a simulation. furthermore it allows for simulation feedback in the form of an event and time overview as well as agent text output in debug or regular mode (agents using the output library).  

[[images/rana_ui_simulation.png | width=640px]]

1. **Event Distribution Precision**. Sets the precision level of event distribution in seconds(should be less than step precision for simulation persistance.
2. **Step Precision**. Defines the precision level of the steps in seconds, default is 1e-3[s] which is 1000 step pr. real-time second.
3. **Runtime**. Simulation runtime in realtime defined in real-time seconds.
4. **Number of agents**. Amount of main agents to load upon simulation initialization (for having multiple types of agents see example on [[using a master agent|the-master-agent]]).
5. **Agent Path**. Path of the main agent file.
6. **Load Map**. Load an 2 dimensional image and a map file (see [[The 2 dimensional map of Rana|the-map]]).
7. **Generate Map**. Generation of an 'empty' map consisting of black pixels (RGB 0,0,0), with `width` and `height` in pixels.
8. **Map Scale**. Sets the scale of the map, which is the amount of pixels that each meter covers (see [[Rana's map|the-map]]).
9. **Initialize**. Start simulation initialization, checks whether a map has been defined and the syntax of the main agents (see [[Common errors in Rana|RanaDebug]]). If the previous checks are successfull it loads up the main agents intialization function (see [[Agent modelling introduction|agent-modelling,-introduction]]).
10. **Simulation Threads**. Defines the amount of computing threads to allocate for the simulation. It is not recommended to set this number higher than the amount of agents active, or the amount of available CPU threads available (see [[Multi-core support in Rana|multi-core-support-information]].
11. **Event overview**. Displays the current amount of both external and internal events (see [[Rana events|Rana Events]]).
12. **Initialize**. Initializes the agents.
13. **Run/Stop**. If the main agent initialization was succesfull this will start the simulation, if a simulation is running this button will stop the simulation.
14. **Time**. Displays the current simulation time in seconds.
15. **Progress Bar**. The progress bar of the simulation which is defined as "current step"/"total step amount".
16. **Delay**. The amount of microseconds the simulation should pause for between each step, this will slowdown the simulation and enable the user to see inspect the simulation live, under normal circumstances a simulation run would run far too fast for the user to see what is going on.
17. **Simulation text output**. Agents can output html messages to the user interface, these messages will be shown here (see [[Agent API, output|the-rana-api]]).
18. **Clear output**. Clears the text output window the output window will not automatically be cleared between each simulation run.

