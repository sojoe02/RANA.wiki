# Agent Modelling

In Rana modelling can be done in the following two ways.

1. **Compile time modelling in C++**. This type of modelling should be reserved for agent behaviour that requires a reasonable level of C++ programming knowledge as well as good knowledge of Rana's C++ agent interface. Writing and running C++ models requires recompilation of Rana.
2. **Run time modelling in Lua**. Rana's lua based modelling interface is very flexible and quite fast, especially if Rana is compiled using the just-in-time Lua engine [LuaJIT](http://luajit.org/). Furthermore a Lua library interface that can provide utility library that either functions by themselves or interfaces with Rana's core and api.

The agent modelling chapters of this Wiki will, for the time being, only concern itself with Lua modelling and Lua library development.

## To DSL or not to DSL

Other multi-agent systems usually provide a domain specific language (DSL) that provides a relatively low thresshold for agent modelling. Here we have found that Lua can with the right amount of library support provide very clean and easy modelling of specific agent behaviour while still having a full featured programming language at the modellers disposal.

## Your First Model





