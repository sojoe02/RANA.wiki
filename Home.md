<p align="center">
  <img src=https://raw.githubusercontent.com/sojoe02/RANA/master/images/ranalogo.png />
</p>

## Introduction

Rana, a multi-agent systems (MAS) simulation tool is offered as an alternative to existing tools such as Netlogo and others. Rana is implemented in C++, Qt and Lua. 

* C++ is used for interfacing with the agent, handling agent events and simulation flow.
* Qt is used for the user interface and graphic representation of the environment and agents. 
* Lua provides a high performance run-time agent modelling language, with Just-in-time compilation support.

Rana has, in it's current iteration, evolved into a multi-purpose simulation and modelling tool for multi-agent systems.

### History

The first, and rather crude iteration of Rana (Kasterberous) was originally conceived as part of a master thesis that sought to enable real-time multi-agent system(MAS) simulation of male frog communication in a frog chorus. Kasterberous provided a proof of concept that showed that real-time multi-agent simulations is feasible on modern personal computers. It is on that proof of concept that Rana was built.

## Technology

RANA is implemented via three technologies, each covering different aspects of the framework.
- C++(11/14) for the simulation for and agent interface.
- Lua for run-time agent design (either via [official Lua](https://www.lua.org) or [luaJIT](http://luajit.org/), Luajit is supported as it offers much better performance in agent behaviour than regular Lua).
- Qt is used for the user interface, graphics presentation and parts of the API.

## License

Rana is released under the [GPL-3.0](http://www.gnu.org/licenses/gpl-3.0.en.html) license.



 
