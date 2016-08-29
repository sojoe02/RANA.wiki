# Module Overview

This is an overview of the modules provided with Rana.

## Agent

Agent manipulation module, that allows for adding and removing agents and joining event groups (module name `ranalib_agent`).

|Function | Arguments | Description |
|---|---|---| 
|addAgent | `path, positionX, positionY` | Adds an agent, with the given path, the path is relative. If no position X or Y is given a random position will set for the new agent. Returns the ID of the new agent|
|removeAgent |`ID`| Removes the agent with the given `ID` if it exists. Returns true if successful|
|joinGroup| `groupID`| Add this agent to an event group, if the group does not exist a new one will be made |
|leaveGroup| `groupID`| remove this agent from an event group. Returns true if successful and false if the agent is not member of that group |
|setStepMultiple | `multiple` | Defines the `StepMultiple` variable with error checks. Returns true if successful. |
|changeColor|optionTable `{id=ID, r=0, g=0, b=0, alpha=255}`| changes the color of an agent e.g `Agent.changeColor{r=255,g=123}`, returns a boolean denoting whether the color values are valid or not|

## Collision detection

Provides the ability to check positions for the presence of agents via a map-wide collision grid. Collision detection is handled by a position mapping implementation separate from the Rana core that otherwise handles movement. Only an agent that sets the `GridMovement` boolean to `true` either during it's initialization phase or when moving will be registered in the collision grid (see [[the collision detection|collision-detection]] for an example). 

As agent positions are floating point values with 64 bit precision, the grid needs to be defined at a certain precision level. At scale 1 the grid considers all agents within 1 meter on the same spot. E.g one agent on `1.323,1.321` and another on `1.9,1.732` will be considered to be on the same spot. It is possible to control the scale of the grid by re-initializing the grid with a different scale, the scale must be a multiple of 10 E.g. 0.01 or 100. 

|Function | Arguments | Description |
|---------|----------|-------------|
|checkPosition| `x, y` | checks whether there are any agent on `x,y` and returns a table with agent IDs present on the `x,y` position. If the agent checks it's own position it will get it's own Id back along with other agents present|
|checkCollision | `x, y` | checks for collision on x,y return `true` if there is one|
|addPosition | `x, y, ID` | Adds a position to the collision grid on position x,y with ID |
|updatePosition | `newX, newY, ID` | Updates a position on the map, this is not needed for standard collision detection, as an agents positions on the collision grid is automatically updated if `GridMovement` is set to true |
|updatePositionIfFree| `newX, newY, ID` | Updates a position on the map, if that position is free of other agents. This is handled atomically across execution threads |
|reinitializeGrid| `scale` | Sets the precision of the collision grid, default is 1[m]. Scale is defined in meters. This will clear all existing positions |
|radialCollisionScan| `radius` | Very fast radial scanning via an API call, will return a nested table with all ID's and their position X and Y within range of the agent in a given radius. Unlike checkCollision this function will not return the agent itself, e.g `{[1]={posX=161,posY=146,id=52 },[2]={posX=174,posY=147,id=21 }}`. Returns `nil` if no agents are found. for an example see agent `09_radial_scanner.lua`.|

## Core

Provides core functionality, such as retrieval of current time (module name `ranalib_core`).

|Function | Arguments | Description |
|---------|----------|-------------|
| stopSimulation | | Stops the simulation and runs `cleanUp` for all the agents|
| time || returns the current time of the simulation in seconds(64bit precision)|

## Event

Module for event distribution (Module name `ranalib_event`).

|Function | Arguments | Description |
|---------|----------|-------------|
|emit | optionTable `{speed, description="event", table, targetID and targetGroup}` | Emission of events with dynamic arguments. E.g `Event.emit{speed=343, targetID=1,description="foo"}`|

The table argument can either be a string representation of a Lua table or a lua Table. To optimize performance it is best to initialize event tables if simulation performance is important.

```Lua
--Lua table 
table = {id=ID, desc=myID}
--Lua table initialized as a string
tableString = "{id="..ID..",desc=myID}"
```

## Map

Provides map interaction and scanning capability to the agent. These functions allows the agent to read and write to the 2D map in Rana, see [[map manipulation agent|map manipulation]].

|Function | Arguments | Description |
|---|---|---| 
|checkColor|`x, y`| Checks the color of the given x,y coordinate, returns a table with the R,G and B values|
|modifyColor|`x, y, r, g, b`| Changes the color of a given `x,y` coordinate. `r,g,b` are channel red greed and blue respectively, they are 8 bit values and must be between 0 and 255.|
|getRadialMask|`radius`| returns a table with valid coordinates within the given radius, uses the same fast algorithm as the radial collision detection algorithm, `09_radial_scanner.lua` also displays this feature|

## Shared

Allows agents to share values of type number, table or string in central registers using a key, tables and strings share the same register (module name `ranalib_shared`). 

|Function | Arguments | Description |
|---|---|---| 
|storeTable | `key, table, check` | Adds a lua table to the register, `check` is a boolean that if true will ensure that various error checks are performed before submitting a value to the register (default is `false`) |
|getTable | `key` | Retrieves a table from the register, if it exists |
|storeString | `key, string, check` | Adds a string table to the register |
|getString |  `key` | Retrieves a string from the central register if it exists|
|storeNumber | `key, number, check` | Adds a number to the central number register |

## Statistics

Provides a number of rudimentary function to enable probabilistic agent functionality.

|Function | Arguments | Description |
|---|---|---| 
|randomInteger| `int1, int2` | returns a random non-floating point value of `[int1`,`int2`] |
|randomFloat | `float1, float2` | returns a random floating point value of `[float1`,`float2`[ |
|randomMean | `deviation, mean` | returns a random floating point value with the mean and deviation provided |
|roundToStep | `value` | rounds a random floating point number to the step precision of the current simulation|
