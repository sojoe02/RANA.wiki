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

```lua 
-- Import valid Rana lua libraries.
Event = require "ranalib_event"
```

### Agent initialization

Here we have the first function for the agent. The syntax is standard lua, all function definitions and control statements start with the command and concludes with end.

```lua
function initializeAgent()
	say("Agent #: " .. ID .. " has been initialized")
end
```

Here the agent writes as simple message to the output panel in the form of a concatenated string, in Lua concatenation is done via double punctuation. ID is a number, a static variable passed down from the simulation core.

There is a number of variables being passed down from the simulation core some are considered static, meaning that they are defined by the simulation core, and the agent should never redefine them. Others are agent specific variables that can be updated dynamically by the agent (see [[]]

```lua

```




