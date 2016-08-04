## Introduction

Rana, a multi-agent systems (MAS) simulation tool is offered as an alternative to existing tools such as Netlogo and others. Rana is implemented in C++ and Lua and has two dependencies Lua and QT. QT is used for the user interface and graphic feedback and Lua is used to provied a high performance runt-time agent modelling language.

### History

The first, and rather crude, iteration of RANA was originally concieved as part of a master thesis that sought to enable real-time multi-agent system(MAS) simulation of male frog communication in a frog chorus. RANA has, in it's current iteration, evolved into a multi-purpose simulation and modelling tool for real-time multi-agent systems.

## Technology

RANA utilise three technologies, each covering different aspects of the framework.
- C++(11) for the simulation for and agent interface.
- Lua for agent design (either via [official Lua](https://www.lua.org) or [luaJIT](http://luajit.org/), Luajit is supported as it offers much higher performance than regular Lua).
- Qt has been used for the user interface, graphics presentation and parts of API.

## License

Rana is released under the [GPL-3.0](http://www.gnu.org/licenses/gpl-3.0.en.html) license.



 
