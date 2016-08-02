# Rana's API

In Rana there is a seperate API that allows agents and modules to interact with the Ranas C++ API libraries and the simulation core.

The API provides a number of functions that provides a wide range of functionality. It is highly recommended to develop modules to interact with the API in order to provide clean agent designs and error checks. If any of the API functions are invoked with invalid arguments Rana will throw an exception and halt the simulation.

##Output

These functions have been developed to be called directly by the agent, no module is needed.

|Function		|Arguments	|Description		|
|:-----------------------|:-------------|:----------------------|
|**l_print**		|*string* |Prints *string* which is an html formatted string to simulation output.|
|**l_debug** 	|*string*| Same as l_print, though the output of this can be disabled in the menu|
|**say** | *string* | see `l_debug`|
|**shout**| *string* | see `l_print`|

## Map
|Function		|Arguments	|Description		|
|:-----------------------|:-------------|:----------------------|
|**l_modifyMap**	|*x, y, R, G, B*|	Changes the color of the map, at *x,y*, where *R, G* and *B* corresponds to a signed 8 bit integer,  red, green and blue |
|**l_checkMap**|*x,y*| Returns the 8 bit signed(0-255) R,G and B values of a specific section of the map. Will return 256,256,256 if the position checked is out of bounds.|

##Shared Values

|Function		|Arguments	|Description		|
|:-----------------------|:-------------|:----------------------|
|**l_addSharedNumber**	|*key, number*| adds *number*(64 bit float) to a shared hash-map, indexed by *key* of type string|
|**l_getSharedNumber**	|key| returns the number associated with *key*, if *key* does not exist it returns "no_value"|
|**l_addSharedString**	|*key, string*| adds *string* to a shared hash-map, with *key* of type string. E.g. this can be used to store serialized tables|
|**l_getSharedString**	|*key*| returns the string associated with *key*, if *key* does not exist it returns "no_value"|

##Utility

|Function		|Arguments	|Description		|
|:-----------------------|:-------------|:----------------------|
|**l_speedOfSound**	|*myX, myY, origX, origY, propspeed*| Calculates the arrival microstep, for something that propagates from *origX,origY* to *myX,myY* with the speed of *propspeed* (m/s) |
|**l_distance**	|myX, myY, origX, origY| Calculates the amount of units between myX,myY and origX,origY|
|**l_getRandomFloat**	|*float1, float2*	| Returns a 64 bit float between [*float1,float2*[, uses Mersenne twister with a simulation central seed|
|**l_getRandomInteger**|*uint1, uint2*	| Returns a 64 unsigned integer between [*uint1, uint2*], uses Mersenne twister with a simulation central seed|
|**l_getEnvironmentSize**	||Returns width and height of the environment(starts at 0)|


##Simulation Variables

|Function		|Arguments	|Description		|
|:-----------------------|:-------------|:----------------------|
|**l_currentTime**	||Returns the current microstep.|
|**l_getMacroFactor**	||Returns the macrofactor of the simulator|
|**l_getTimeResolution**	||Returns the microresolution |
|**l_getEnvironmentSize**	||Returns width and height of the environment(starts at 0)|
|**l_getAgentPath**			||Returns two strings, the path of the agent(no filename) and the filename of the main lua agent file|

##Collision Detection

|Function		|Arguments	|Description		|
|:-----------------------|:-------------|:----------------------|
|**l_initializeGrid** | *scale* | Reinitializes the collision grid, with a new scale, clears the existing one of all data|
|**l_addPosition**| *x,y,ID* | Adds an *x,y* position to the collision table, with an agent *ID*. This can be used multiple times to occupy more than one square.|
**l_updatePosition**	|*oldX, oldY, newX, newY, ID*| Updates a position from *oldX,oldY* to *newX,newY* in order for **l_checkPosition** and **l_checkCollision** to work the agents have use this whenever they change position. This will also add the agent to the collision table regardless of whether it exists or not|
|**l_checkPosition**	|*x, y*| Returns a list of the ID's of the agents at position x,y|
|**l_checkCollision**	|*x, y*| Returns a boolean that is true if an agent is occupying x,y|

##Simulation Manipulation

|Function		|Arguments	|Description		|
|:-----------------------|:-------------|:----------------------|
|**l_stopSimulation**	|| Tells the simulation core to stop the current simulation when the next macroStep is done|
|**l_addAgent** |*x,y,z,path,filename* | Adds a new agent at a given *x,y* and *z* position using *path* and *filename*, the simulation will stop with a warning if the agent source cannot be found. Returns the id of the new agent|
|**l_removeAgent** | *id* | Removes agent with *id*. Returns true or false depending on whether removal is successful. This will also clear the Agent from the collision table| 