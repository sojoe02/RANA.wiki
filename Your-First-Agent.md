# A Simple Ping Pong agent

The first agent we are going to describe here is a very simple one. It's behaviour is as follows.

* It initializes at a random position on the map (given to it by default by the simulation core).
* Emits a ping event at random times.
* Emits a pong event if it receives a ping.

We will go through the various sections of the code for this agent and describe each one.

## Using Rana Modules

First the agent loads up the Event module, while the agent can emit events using the native C++/Lua API interface, the Event module offers a safe, simple and flexible way to emit events, using the module will have little to no impact on simulation performance.
The agent also loads up the statistics module in to enable generation of random numbers.

```lua 
-- Import Rana lua modules.
Event = require "ranalib_event"
Stat = require "ranalib_statistic"
```

## Agent initialization

Here we have the first function for the agent. The syntax is standard Lua, all function definitions and control statements start with the `command` and concludes with `end`.

```lua
function initializeAgent()
	say("Agent #: " .. ID .. " has been initialized")
end
```

Here the agent writes as simple message to the output panel in the form of a concatenated string, in Lua concatenation is done via double punctuation. ID is a the agents run time unique id, it is a static variable passed down from the simulation core.

There is a number of variables being passed down from the simulation core some are considered static, meaning that they are defined by the simulation core, and the agent should never redefine them. Others are agent specific variables that can be updated dynamically by the agent (see [[Agent Variables|agent-variables]] for more information).

## Handling Incomming Events

In order to enable the agent to deal with incomming events it must implement the `handleEvent` function. This function is executed by the simulation core when the agent receives an event. It is called with the following arguments.

* **sourceX and sourceY**. The X and Y position for the origin of the event.
* **sourceID**. The ID of agent that emitted the event.
* **eventDescription**. The event description string (can be defined upon event emission).
* **eventTable**. An event specific Lua table (see [[Events|Rana Events]]).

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

This particular handle event function checks the description string of the event and does the following. 

* If the event has the description of "ping". 
 * Sends a message to Rana's output window that writes out the message stored in the event table, we call this 'say' in Rana terminology.
 * Emits a new event with a propagation speed of 343[ms] and a description of "pong" targeted at the agent that emitted the ping.
* If the event has the description of "pong".
 * Say that it received a "pong" from an agent along with that agent's ID.

## Taking a step

If the simulation is configured to enable the agent to take a step once every millisecond (default), agents will be queried for an action 1000 times every simulated second. This 'action' is in the form of the `takeStep` function. The step resolution for agents can be redefined individually (see [[agent variables|agent-variables]]).

```lua
function takeStep()

	if Stat.randomInteger(1,1000) == 1 then
		say("Agent:"..ID.." is emiting ping")
	 	Event.emit{speed=343, description="ping",table={msg="I am agent "..ID}}
	end
end
```

When the agent is queried for a step it will retrieve a random integer between 1 and 1000 from the statistics library if the number is equal to 1 it will write a message to the output window and emit an event with a description of ping and a table holding a message for the receiver.

## Cleaning up
When the simulation is done with it's final step it will query all agents for their cleanUp function (if it exists). This allows agents to wrap up loose ends, such as data processing, writing data set files etc. 

```lua
function cleanUp()
	say("Agent #: " .. ID .. " is done\n")
end
```

Once the simulation is done this agent merely states that it is done along with it's ID.

## Output

Simulation output for five agents randomly placed in a 200[m<sup>2</sup>] environment.

```
...
Agent:1 is emiting ping
Agent: 4 received a ping from: 1, saying: I am agent 1
Agent: 3 received a ping from: 1, saying: I am agent 1
Agent: 1 received a pong from agent: 5
Agent: 2 received a ping from: 1, saying: I am agent 1
Agent: 5 received a ping from: 1, saying: I am agent 1
Agent: 4 received a ping from: 1, saying: I am agent 1
Agent: 3 received a ping from: 1, saying: I am agent 1
Agent: 1 received a pong from agent: 5
Agent: 2 received a ping from: 1, saying: I am agent 1
Agent: 1 received a pong from agent: 4
Agent: 1 received a pong from agent: 3
Agent: 1 received a pong from agent: 2
Agent: 1 received a pong from agent: 4
Agent: 1 received a pong from agent: 3
Agent: 1 received a pong from agent: 2
...
```

## Final Remarks

This is basically all that is required to build a simple fully functional agent in Rana. It is not too satisfactory though and in order to enable more complex behavior one should get more familiar with Rana's API and the possibilities opened up by using Lua tables as information containers in events. 