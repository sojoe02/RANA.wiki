# Agent Modelling

In Rana modelling can be done in the following two ways.

1. **Compile time modelling in C++**. This type of modelling should be reserved for agent behaviour that requires a reasonable level of C++ programming knowledge as well as good knowledge of Rana's C++ agent interface. Writing and running C++ models requires recompilation of Rana.
2. **Run time modelling in Lua**. Rana's lua based modelling interface is very flexible and quite fast, especially if Rana is compiled using the just-in-time Lua engine [LuaJIT](http://luajit.org/). Furthermore a Lua module interface that can provide pure lua functions or more advanced performance critical functions that interface with Rana's core and api.

The agent modelling chapters of this Wiki will, for the time being, only deal with Lua modelling and Lua library development.

## To DSL or not to DSL

Other multi-agent systems simulators usually provide a domain specific modelling langauge, that provides a relatively low learning thresshold for agent modelling.

In Rana we have found that Lua with the right level of module support provides a clean and easy of use modelling language. Lua makes for a nice language to define specific agent behaviours while still being a full featured programming language offering a powerful set of tools to the agent modeller.




