# Moving via Agent Variables

Using the movement specific variables introduced in the previous [[chapter|agent-variables]]. It is possible to implement a very simple, yet fully functional agent that moves around the map.

```lua
Stat = require "ranalib_statistic"

function takeStep()

	if Moving == false then
		--Get a set of random numbers for destination
		DestinationX = Stat.randomInteger(1, ENV_WIDTH)
		DestinationY = Stat.randomInteger(1, ENV_HEIGHT)		
		Speed = 5 --set the speed to 5[m/s]
	end

end
``` 