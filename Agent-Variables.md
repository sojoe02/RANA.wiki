#Agent Variables

To expand the functionality of agents Rana has an API that greatly expands agent functionality enabling things such as movement, stopping a simulation and adding/removing agents.

Furthermore agents also has a number of variables defined by the simulation core upon agent initialization. Some of these are static while others like position can be manipulated by the agents individually.

## Agent Variables

Two types of variables exist mutable and immutable. 

### Immutable Variables

Immutable variables are considered static and basically ensures that the agent has useful simulation specific variables, they are. 

* **ID**. The id of the agent. This is a number that is unique to that agent, and helps the simulation core identify agents for event distribution and step queries. 
* **STEP_RESOLUTION**. The step resolution of the simulation (see [[Rana's core|rana's-core]].
* **EVENT_RESOLUTION**. The event distribution resolution of the simulation (see [[Rana's core|rana's-core]].
* **ENV_WIDTH**. Width of the simulation environment in meters.
* **ENV_WIDTH**. Height of the simulation environment in meters.

It is very important to note that immutability of the above variables is purely contextual and not enforced by the Lua interpreter (more about immutable objects on [lua-users.org](http://lua-users.org/wiki/ImmutableObjects)). Therefor it is possible for agents to overwrite them. Overwriting them will not affect the simulation core as these variables are local copies of global static C++ values, however it will affect the Lua libraries and thus coause inconsistencies in agent behaviour.

### Mutable Variables

Mutable variables are values that are design to be changed by the agent or a library. These variables will be read by the simulation core after every _step_ taken by the agent. They are also agent specific so each agent has a separate value for each of them.

* **PositionX** The X position of the agent on the map.
* **PositionY** The Y position of the agent on the map.
* **StepMultiple** Amount of steps to skip. E.g if the step resolution is 1e-3 the agent takes 1000 steps pr. second, a StepMultiple of 1000 will set the agent step resolution to 1, and thus reduce the amount of steps taken by the agent to 1 pr second (1000 x 1e-3). A value of 0 will remove the agent from the step flow completely though it will still execute it's _handleEvent_ when it register an incomming event.








