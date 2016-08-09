# Setting Up an Experiment

The userinterface only allows for a single agent behaviour file to be loaded pr. simulation. Oftentimes one would like to run simulation containing various types of behaviours. 

This is where the `ranalib_agent` module comes into play. Using this it is possible to setup experiments via a 'master' agent that upon initialization add the agent needed for the experiment.

## The Experiment

In this experiment we want to have a bat robot that moves along a set of poles on the left and right. The robot will emit a sound and listen to the reflections of the poles and gravitate towards the highest density of reflections.

## The Master Agent

This agent sets up an experiment by placing the poles agent and the robot agent.

```Lua
Agent = require "ranalib_agent"

function initializeAgent()

	say("Master Agent#: " .. ID .. " has been initialized")
	-- Add poles to the left
	for i=1, ENV_WIDTH/10-1 do
		Agent.addAgent("05_pole.lua",i*10, ENV_HEIGHT-150)	
	end
	-- Add poles to the right
	for i=1, ENV_WIDTH/20-1 do
		Agent.addAgent("05_pole.lua",i*20, ENV_HEIGHT-50)
	end
	PositionX = -1
	PositionY = -1
	Agent.addAgent("05_bat.lua")
end
```
Code for the bat and pole agents can be reviewed [here](https://github.com/sojoe02/RANA/blob/master/lua_agents/05_bat.lua) and [here](https://github.com/sojoe02/RANA/blob/master/lua_agents/05_pole.rua).

### Initial Map
[[images/rana_master_experiment.png | width = 320px]]


## Removing the master.

Once the Master has set up the experiment, it will remove itself. Removal of agents cannot be done at agent initialization due to a limitation in the engine. Removal of agents has to be done during either during the eventhandling- or step phase. 

If an agent removes itself, removal of the agent will happen after the current active `handleEvent` or `takeStep` function.

```Lua
function takeStep()
	Agent.removeAgent(ID)
end
```

## Running the Experiment

Upon pressing run the experiment can be executed and the behaviour of the bat-robot can be observed.

### Map Output

[[movies/master.gif]]

