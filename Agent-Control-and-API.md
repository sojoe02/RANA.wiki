#Agent control and API

To expand the functionality of agents Rana has an API that greatly expands agent functionality enabling things such as movement, stopping a simulation and adding/removing agents.

Furthermore agents also has a number of variables defined by the simulation core upon agent initialization. Some of these are static while others like position can be manipulated by the agents individually.

## Agent Variables

Two types of variables exist mutable and unmutable. 

Unmutable variables are considered static and basically ensures that the agent has useful simulation specific variables, they are.

* **ID** The id of the agent. This is a number that is unique to that agent, and helps the simulation core identify agents for event distribution and step queries. 
* **