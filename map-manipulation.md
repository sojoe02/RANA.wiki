# The Painter Agent

This agent is designed to show the map module. The map module of Rana is capable of writing and reading colors of the map at any given position. Since the map is affected by scale, the precision of the coloration is defined by the "map scale" parameter.

## Painting the Map

During the agent step phase it will paint a random color to a random position on the map.

```lua
Stat = require "ranalib_statistic"
Map = require "ranalib_map"

function takeStep()
	local x = Stat.randomInteger(0, ENV_WIDTH)
	local y = Stat.randomInteger(0, ENV_HEIGHT)

	Map.modifyColor(x,y,Stat.randomInteger(1,255),Stat.randomInteger(1,255),Stat.randomInteger(1,255)) 
end
```

### Map Output:
[[movies/painter_agent_cropped.gif]]

## Retrieving Map Color Information

During the `cleanUp` phase the agent will retrieve the color from position x=1 and y=1.
and write the values out.

```Lua
function cleanUp()
	local color = Map.checkColor(1,1)
	say("Color at 1,1 is R:".. color.R .. " G:".. color.G .." B:"..color.B)

end
```

### Text Output: 

`Color at 1,1 is R:253 G:243 B:226`