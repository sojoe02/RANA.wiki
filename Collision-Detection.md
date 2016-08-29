# The Grid Mover Agent

It is possible for agents to register themselves to a collision detection table by setting the `GridMove=true`. This will register the agents position to a collision detection table that allows for for other agents to detect their presence on the map.

Gridmovement is governed by a precision level which by default is 1 by 1[m], meaning the map get split into 1,1[m] squares. This precision level can be changed reinitializing the grid with a new scale via the `ranalib_gridmovement.reinitialize(scale)` function (scale is the square size in meters).

This Agent is designed to illustrate how simple collision detection can be utilized. The agent moves towards the center of the map with collision detection on, meaning it will stop as soon as it detects a collision on it's next position.

## Moving Towards the Center of the Map

In `initializeAgent` function we just set a new destination along with a suitable speed and move towards the goal. We do this via the `movement` module.
```Lua
-- Import valid Rana lua libraries.
Stat = require "ranalib_statistic"
Move = require "ranalib_movement"
Collision = require "ranalib_collision"
Utility = require "ranalib_utility"
Agent = require "ranalib_agent"

counter = 1 --variable that allows us to scan less often.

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
This will exhibit a repulsing effect and ensure that agent distribute themselves evenly across the map. The agent will change colors to blue when moving and red when is still.

The `takeStep` function is written as follows
```Lua
function takeStep()
	
	if not Moving then
		
		Agent.changeColor{r=255}

		if counter % 1000 then --only scan once every 1000 step 
			table = Collision.radialCollisionScan(10)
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

## Map Output (500 agents)
[[movies/07_gridmover.lua]]

## Retrieving Collision Information

Upon simulation cleanup the agent will retrieve all agent located at it's position.

```Lua
function cleanUp()
	
	positionTable = {}
	positionTable = Collision.checkPosition(PositionX, PositionY)

	say("agent #"..ID.." has these collisions...")
	 for i = 1, #positionTable do
		say(positionTable[i])
	end
end
```

### Text Output

```
agent #1 has these collisions...
142
349
465
383
214
211
376
76
396
467
39
160
300
4
153
...
156
96
```|