# The Repulser Agent

It is possible for agents to register themselves to a collision detection table by setting the `GridMove=true`. This will register the agents position to a collision detection table that allows for for other agents to detect their presence on the map.

Gridmovement is governed by a precision level which by default is 1 by 1[m], meaning the map get split into 1,1[m] squares. This precision level can be changed by re-initializing the grid with a new scale via the `ranalib_gridmovement.reinitialize(scale)` function (scale is in square meter).

This Agent is designed to illustrate how simple collision detection can be utilized for repulsion mechanics. The agent moves towards the center of the map with collision detection on, meaning it will update it's position in the collision detection grid.

## Moving Towards the Center of the Map

In the `initializeAgent` function we just set a new destination along with a suitable speed and move towards the center. We do this via the `movement` module.

```Lua
-- Import valid Rana lua libraries.
Stat = require "ranalib_statistic"
Move = require "ranalib_movement"
Collision = require "ranalib_collision"
Utility = require "ranalib_utility"
Agent = require "ranalib_agent"

counter = 1 --variable that allows us to scan less often.
repulsionRange = 10 -- the range at which this agent is repulsed

function initializeAgent()
	say("Repulser agent #: " .. ID .. " has been initialized")

	-- move to the center of the map
	Speed = 40	
	Move.to{x= ENV_WIDTH/2, y= ENV_HEIGHT/2}		
	GridMove = true
end
```

## Repulsing the other agents

Once movement is stopped the agent will do radial scans for other agents, if agents are found it will move to a destination that is in the opposite direction of the detected agent, if more than one agent is detected it will choose a random one to move away from.
This will exhibit a repulsing effect and ensure that agent distribute themselves evenly across the map. The agent will change colors to blue when moving and red when still.

The `takeStep` function is written as follows
```Lua
function takeStep()
	
	if not Moving then
		
		Agent.changeColor{r=255}

		if counter % 1000 then --only scan once every 1000 step 
			table = Collision.radialCollisionScan(repulsionRange)
			if table ~= nil then
				--set a random destination modifier
				local destX = Stat.randomInteger(0,10)
				local destY = Stat.randomInteger(0,10)
				
				--get a valid random entry in the table
				local entry = Stat.randomInteger(1,#table)
				
				-- retrieve the colliding agent positon in the table,
				-- and adjust destination modifire accordingly
				if table[entry].posX > PositionX then 
					destX = -destX
				end
				if table[entry].posY > PositionY then
					destY = -destY
				end				
				-- set the new destination and move there
				Move.to{x=PositionX+destX, y=PositionY+destY} 	
			end
		end
		counter = 0
	else
		Agent.changeColor{b=255}
	end

	counter = counter +1
end

```

## Live View Output With 100 Agents)
[[movies/07_gridmover.gif]]
