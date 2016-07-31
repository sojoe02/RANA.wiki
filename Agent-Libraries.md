#Agent Libraries, Making Agent Modelling Easier

As the [[moving agent|the-moving-agent]] example showed, agent modelling can be optimized by the implementation of function- and agent specific libraries that provide generalized functionality for common functions, such as movement, emission of events.
Aside from general functionality libraries can be implemented to provide common functionality for things such as specific animal species and/or different types of robots.

Implementing general behaviour as modules also allows for error checking without polluting the agent behaviour code.

## Module specifics

Rana modules are implemented as [Lua modules](http://lua-users.org/wiki/ModulesTutorial). Lua modules are special function tables that provides a set of module specific functions. 

Modules can be implemented as seperate files or as tables within the agent file itself. If the module is implemented as a seperate file it can be placed in the <Rana_installation_dir>/module directory or in the agent source directory. 

## Module structure of the Movement Module

The move module that we used to simplify the behaviour for the randomly moving have the following functions.
* **to**. Sets a new destination of X and Y for the agent. The agent will move towards that destination.
* **toRandom**. Same as above but instead sets a random set of destination values. 

First we define the module table.

```lua
local ranaLibMovement = {}
```

Then we write a function for general movement.
```lua
function ranaLibMovement.to(options)

	local X = options.x or posX
	local Y = options.y or posY	
	ranaLibMovement.setSpeed(options.speed)

	Moving = true
	DestinationX = X
	DestinationY = Y
end
```
The function has a table argument, that enables the agent behaviour to define any number of valid arguments for the function. In this case the arguments can be.

* **x** Destination on the X plane.
* **y** Destination on the Y plane.
* **speed** Speed of the agent.

So the agent can call the move function in varying ways.

```Lua 
Move.to{y=100} --moves to position 100 in the Y plane.
Move.to{x=100} --moves to 100 ind the X plane.
Move.to{y=100,x=100,speed=25} --moves to 100,100 in the X,Y plane, setting the speed of movement to 25. 
```
The function uses it's own library to set a new value for `Speed` rather than just setting it directly. That is because it's own `setSpeed` function does checks on the speed value to ensure that it is a valid value.

```Lua
function ranaLibMovement.setSpeed(speed)
	if type(speed) == "number" and speed > 0 then
		MovementSpeed = speed	
	end
end
```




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







 

