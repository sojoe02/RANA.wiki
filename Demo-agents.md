# Agent Demonstrations

A number of agents have been developed to show the various features of Rana, they should serve to give an overview of what is possible to to with the current modules and API.

* [[Map Manipulation|map-manipulation]]. Using an agent that paints the map with random colors and reads colors of the map.
* [[Collision Detection|collision-detection]]. An agent that travels from some random position on the map towards a goal and reads all agents at the goal position when it's done.
* [[Using a Master Agent|the-master-agent]]. A demonstration of how multiple types of agents can be initialized in a simulation.
* [[Sharing Values|value-share]]. One agent will at random send events with a key for a stored random number, a string or a table, other agents will retrieve the shared values with the information contained in the events.
* [[Data Collection|Data Collection]]. An agent will act as an oscillator and store data-points of the oscillation. It will on `cleanUp` write the data to a comma separated file for post-processing.

All of the agents in this part are included in some form in the `lua_agents` subdirectory of Rana.
