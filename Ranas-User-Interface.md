#Rana's simulation user interface.

##The Simulation Control Panel
Rana's simulation control panel allows the user to setup and run a simulation. furthermore it allows for simulation feedback in the form of an event and time overview as well as agent text output in debug or regular mode (agents using the output library).  

[[images/rana_ui_simulation.png]]

1. **Event Distribution Precision**. Sets the precision level of event distribution in seconds(should be less than step precision for simulation persistance.
2. **Step Precision**. Defines the precision level of the steps in seconds, default is 1e-3[s] which is 1000 step pr. real-time second.
3. **Runtime**. Simulation runtime in realtime defined in seconds.
4. **Number of agents** Amount of main agents to load upon simulation initialization (see [[agentConfiguration|Agent Configuration, adding and removing agents using the API]]
5. **Agent Path** Path of the main agents
