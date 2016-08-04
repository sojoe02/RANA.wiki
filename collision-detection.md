# The Grid Mover Agent

It is possible for agents to register themselves to a collision detection table by setting the `GridMove=true`. This will register the agents position to a collision detection table that allows for for other agents to detect their presence on the map.

Gridmovement is governed by a precision level which by default is 1 by 1[m], meaning the map get split into 1,1[m] squares. This precision level can be changed reinitializing the grid with a new scale via the `ranalib_gridmovement.reinitialize(scale)` function (scale is the square size in meters).

This Agent is designed to illustrate how simple collision detection can be utilized. The agent moves towards position 1,1 on the map and agent with ID = 1. Will write out all agent ID's on position by simulations end.

## Moving Towards 1,1

Here in `initializeAgent` we just set a new destination along with a fast speed to move towards the goal. 
```Lua
function initializeAgent()
        say("Agent #: " .. ID .. " has been initialized")
	Moving = true
	DestinationX = 1
	DestinationY = 1

	Speed = 40
	GridMove = true
end
```

### Map Output (500 agents):
[[movies/collision.gif]]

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

### Text Output:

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