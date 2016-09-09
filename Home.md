<p align="center">
  <img src=https://raw.githubusercontent.com/sojoe02/RANA/master/images/ranalogo.png />
</p>

## Introduction

Rana, a multi-agent systems (MAS) simulation tool is offered as an alternative to existing tools such as Netlogo and others. Rana is especially good at simulations where agent interactions have a fundamental effect on the output of a simulation. To support this Rana has a real-time engine that allows for very high precision levels for internal(neural) and external actions. External agent actions such as emission of sound will propagate throughout the environment in real-time and agents will also move in real time. 

Rana is designed in such a way that simulation output is purely design dependent. Meaning that Rana's output given a certain simulation design will be the consistent across platforms regardless of complexity.

Rana has, in it's current iteration, evolved into a multi-purpose simulation and modelling tool for MAS simulations.

### History

The first, and rather crude iteration of Rana (Kasterberous) was originally conceived as part of a master thesis that sought to enable real-time multi-agent system(MAS) simulation of male frog communication in a frog chorus. Kasterberous provided a proof of concept that showed that real-time multi-agent simulations is feasible on modern personal computers. It is on that proof of concept that Rana is built.

## Technology

* C++ is used for agent interfacing, handling of agent events and simulation flow.
* Qt is used for the user interface and graphic representation of the environment and agents. 
* Lua. Ranas primary design language is based on Lua. It provides a high performance run-time agent modelling language, with Just-in-time compilation support via [official Lua](https://www.lua.org) and [luaJIT](http://luajit.org/).

## License

Rana is released under the [GPL-3.0](http://www.gnu.org/licenses/gpl-3.0.en.html) license.



 
