# Agent Movement

Using the movement specific variables introduced in the previous [[chapter|agent-variables]]. Below is the code for a very simple, yet fully functional agent that moves to a random destination.

```lua
Stat = require "ranalib_statistic"
Speed = 5

function takeStep()
	if Moving == false then
		--Get a set of random numbers for destination
		DestinationX = Stat.randomInteger(1, ENV_WIDTH)
		DestinationY = Stat.randomInteger(1, ENV_HEIGHT)
		Moving = true
	end
end
```
As you can probably see the value of `Moving` can both be manipulated by the agent and the simulation core. The core will set the value for `Moving` to `false` whenever either of the agents position values are different from it's destination values.
This means that for an agent to move it will need to set a set destination value for X and/or Y and then set `Moving` to `true`.

## Map Output
[[movies/cropped_moving_agent.gif| width=320px | right]] 



## Simplifying Movement Code
We can make the movement agent even simpler by developing a dedicated movement module that provides the agent with a function that allows it to move at random.

So we can just have the following behaviour code for the agent, code that is both cleaner, shorter and easier to read.

```lua
Move = require "ranalib_movement"
Speed = 5

function takeStep()
	if Moving ~= true then Move.toRandom()	end
end
```

