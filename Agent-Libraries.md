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

### Module definition
At the beginning of the module we define the module table. and at the very end of the module we return that table. All functionality of the module must reside between these two lines of code.

```lua
local ranaLibMovement = {}
-- All ranaLibMovement functions here
return ranaLibMovement
```
Libraries can have local variables and anonymous functions.

### The Movement Function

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

### Checking Validity of Arguments
The `to` function uses another function to set a new value for `Speed` rather than just setting it directly. That is because the `setSpeed` function performs checks on the speed value to ensure that it is valid.

```Lua
function ranaLibMovement.setSpeed(speed)
	if type(speed) == "number" and speed > 0 then
		MovementSpeed = speed	
	end
end
```
In Lua any variable can have any type assigned to it therefor it is prudent to check whether the type provided is valid for a certain functionality.

### The Move to Random Function, Using the Rana API.

So this is where it get's a bit complicated. In order to provide the `toRandom` function we use Rana's API functionality for retrieving a random non floating point number.

```Lua
function ranaLibMovement.toRandom(speed)

	local speed = speed or nil
	local x = l_getRandomInteger(0,ENV_WIDTH)
	local y = l_getRandomInteger(0,ENV_WIDTH)

	ranaLibMovement.to{x=x, y=y, speed=speed}
end
```










 

