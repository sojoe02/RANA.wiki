# Rana modules

Rana provides a number of modules to make interfacing with Rana easier and more convenient. Previously we have used the Event, Movement and Statistic module. 
Modules are always initialized by assigning a value to the path of the module. E.g

```Lua
Event = require "ranalib_event"
```

If the module is placed in <rana_install_dir>/modules or in the agent directory a relative path can be provided. Otherwise the path must be absolute.

# Provided Modules

The provided modules are currently meant to provide basic support for movement, event handling, statistics etc.
etc.

## Event

Module for event distribution (Module name `ranalib_event`).

|Function | Arguments | Description |
|---------|----------|-------------|
|emit | option table with _speed, description, table, targetID and targetGroup_| Emission of events with dynamic arguments. E.g `Event.emit{speed=343, targetID=1,description="foo"}`|

The table argument can either be a string representation of a Lua table or a lua Table. To optimize performance it is best to initialize event tables if simulation performance is important.

```Lua
--Lua table 
table = {id=ID, desc=myID}
--Lua table initialized as a string
tableString = "{id="..ID..",desc=myID}"
```

## Core

Provides core functionality, such as retrieval of current time (module name `ranalib_core`).

|Function | Arguments | Description |
|---------|----------|-------------|
|stopSimulation | | Stops the simulation and runs `cleanUp` for all the agents|
|time || returns the current time of the simulation in seconds(64bit precision)|

## Agent

Agent manipulation module, that allows for adding and removing agents and joining event groups (module name `ranalib_agent`).

|Function | Arguments | Description |
|---|---|---| 
|addAgent | _path, positionX, positionY_ | Adds an agent, with the given path, the path is relative. If no position X or Y is given a random position will set for the new agent. Returns the ID of the new agent|
|removeAgent |_ID_| Removes the agent with the given _ID_ if it exists. Returns true if successful|
|joinGroup| _groupID_| Add this agent to an event group, if the group does not exist a new one will be made |
|leaveGroup| _groupID_| remove this agent from an event group. Returns true if successful and false if the agent is not member of that group |
|setStepMultiple | _multiple_ | Defines the `StepMultiple` variable with error checks. Returns true if successful. 

## Shared

Allows agents to share values of type number, table or string in central registers using a key, tables and strings share the same register (module name `ranalib_shared`). 

|Function | Arguments | Description |
|---|---|---| 
|storeTable | _key, table, check_ | Adds a lua table to the register, _check_ is a boolean that if true will ensure tat various error checks are performed before submitting a value to the register (default is false) |
|getTable | _key_ | Retrieves a table from the register, if it exists |
|storeString |_key, string, check_ | Adds a string table to the register |
|getString | _key_ | Retrieves a string from the central register if it exists|
|storeNumber | _key, number, check_ | Adds a number to the central number register |

## Statistics

Provides a number of rudimentary function to enable probabilistic agent functionality.

|Function | Arguments | Description |
|---|---|---| 
|randomInteger| _int1, int2_ | returns a random non-floating point value between _int1_ and _int2_|
|randomFloat | _float1, float2_ | returns a random floating point value between _float1_ and _float2_ |
|randomMean | _deviation, mean_ | returns a random floating point value with the mean and deviation provided |
|roundToStep | _value_ | rounds a random floating point number to the step precision of the current simulation|











 


