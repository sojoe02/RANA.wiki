# Agent Modelling

In Rana modelling can be done in the following two ways.

1. **Compile time modelling in C++**. This type of modelling should be reserved for agent behaviour that requires a reasonable level of C++ programming knowledge as well as good knowledge of Rana's C++ agent interface. Writing and running C++ models requires recompilation of Rana.
2. **Run time modelling in Lua**. Rana's lua based modelling interface is very flexible and quite fast, especially if Rana is compiled using the just-in-time Lua engine [LuaJIT](http://luajit.org/). Furthermore a Lua library interface that can provide utility library that either functions by themselves or interfaces with Rana's core and api.

The agent modelling chapters of this Wiki will, for the time being, only concern itself with Lua modelling and Lua library development.

## To DSL or not to DSL

Other multi-agent systems usually provide a domain specific language (DSL) that provides a relatively low thresshold for agent modelling. Here we have found that Lua can with the right amount of library support provide very clean and easy modelling of specific agent behaviour while still having a full featured programming language at the modellers disposal.

## Your First Agent

The first agent we are going to describe here is a very simple one. It's behaviour is as follows.

* It initializes at a random position on the map (given to it by default by the simulation core).
* Emits a ping event at random times.
* Emits a pong event if it receives a ping.

We will go through the various sections of the code for this agent and describe each one.

### Loading Lua Library.

First the agent loads up the Event library, while the agent can emit events using the native C++/Lua API interface, the Event library offers a safe, simple and flexible way to emit events, as a bonus using the library will have little to impact on simulation performance.
Then it loads the statistics library in to enable generation of random numbers.

```lua 
-- Import valid Rana lua libraries.
Event = require "ranalib_event"
Stat = require "ranalib_stat"
```

### Agent initialization

Here we have the first function for the agent. The syntax is standard lua, all function definitions and control statements start with the command and concludes with end.

```lua
function initializeAgent()
	say("Agent #: " .. ID .. " has been initialized")
end
```

Here the agent writes as simple message to the output panel in the form of a concatenated string, in Lua concatenation is done via double punctuation. ID is a number, a static variable passed down from the simulation core.

There is a number of variables being passed down from the simulation core some are considered static, meaning that they are defined by the simulation core, and the agent should never redefine them. Others are agent specific variables that can be updated dynamically by the agent (see [[Advanced agent modelling|advanced-agent-modelling]] for more info.

### Handling Incomming Events

In order to enable the agent to deal with incomming events it must implement the _handleEvent_ function. This function is executed by the simulation core when the agent receives an event. It takes the following arguments.

* **sourceX and sourceY**. The X and Y position for the origin of the event.
* **sourceID**. The ID of agent that emitted the event.
* **eventDescription**. The event description string (can be defined upon event emission).
* **eventTable**. An event specific Lua table (see [[Advanced agent modelling|advanced-agent-modelling]]).

```lua
function handleEvent(sourceX, sourceY, sourceID, eventDescription, eventTable)	

	if eventDescription == "ping" then	
		say("Agent: "..ID .." received a ping from: "..sourceID ..", saying: "..eventTable.msg)
		Event.emit{targetID=sourceID, speed=343, description="pong"}

	elseif eventDescription == "pong" then		
		say("Agent: "..ID.." received a pong from agent: ".. sourceID)
	end
end
```

This handle event function checks the description string of the event and does the following. 

* If the event is has the description of "ping". 
 * Sends a message to Rana's output window that writes out the message stored in the event table, we call this 'say' in Rana terminology.
 * Emits a new event with a propagation speed of 343[ms] and a description of pong targeted at the agent that emitted the ping.
* If the event has the description of "pong".
 * Say that it received a pong from an agent along with that agent's ID.

### Taking a step

If the simulation is configured to enable agent to take a step once every millisecond (default), agents will be queried for an action 1000 times every simulated second. This 'action' is in the form of the _takeStep_ function. The step resolution for agents can be redefined individually (see [[Controlling agent precision|controlling-agent-precision]]).

```lua
function takeStep()

	if Stat.randomInteger(1,1000) == 1 then
		say("Agent:"..ID.." is emiting ping")
	 	Event.emit{speed=343, description="ping",table={msg="I am agent "..ID}}
	end
end
```

When the agent is queried for a step it will retrieve a random integer between 1 and 1000 from the statistics library if the number is equal to 1 it will write a message to the output window and emit an event with a description of ping and a table holding a message for the receiver.

### Cleaning up
When the simulation is done with it's final step it will query all agents for their cleanUp function (if it exists). This allows agents to wrap up loose ends, such as data processing, writing data set files etc. 

```lua
function cleanUp()
	say("Agent #: " .. ID .. " is done\n")
end
```

Once the simulation is done this agent merely states that it is done along with it's ID.


