#Agent Libraries, Making Agent Modelling Easier

As the [[moving agent|the-moving-agent]] example showed, agent modelling can be optimized by the implementation of function- and agent specific libraries that provide generalized functionality for common functions, such as movement, emission of events.
Aside from general functionality libraries can be implemented to provide common functionality for things such as specific animal species and/or different types of robots.

## Module specifics

Rana modules are implemented as [Lua modules](http://lua-users.org/wiki/ModulesTutorial). Lua modules are special function tables that provides a set of module specific functions. 

Modules can be implemented as seperate files or as tables within the agent file itself. If the module is implemented as a seperate file it can be placed in the <Rana_installation_dir>/module directory or in the agent source directory. 

## Module structure

The move module that we used to simplify the behaviour for the randomly moving have the following functions.
* **to**. Sets a new destination of X and Y for the agent. The agent will move towards that destination.
* **toRandom**. Same as above but instead sets a random set of destination values. 
* **setSpeed**. Sets a new value for `Speed`.

```lua
local ranaLibMovement = {}

-- Move to a postion on the map if the right option arguments are given.
-- Example: to{x=100, x=100, speed=4} Moves to a position 100,100 on the map 
-- with a speed of 5 meters pr second
function ranaLibMovement.to(options)

	local X = options.x or posX
	local Y = options.y or posY
	local collision = options.collision or false
	
	ranaLibMovement.setSpeed(options.speed)

	Moving = true
	DestinationX = X
	DestinationY = Y

end

--Moves to a valid random position on the map, movementspeed is optional.
function ranaLibMovement.toRandom(speed)

	local speed = speed or nil

	ranaLibMovement.to{x=l_getRandomInteger(0,ENV_WIDTH), y=l_getRandomInteger(1,ENV_HEIGHT), speed=speed}

end

-- Sets movement speed of the agent
-- @Param speed the speed of the agent in meters pr. second. has to have a value above 0
function ranaLibMovement.setSpeed(speed)

	if type(speed) == "number" and speed > 0 then
		MovementSpeed = speed	
	end

end

return ranaLibMovement
```







 

