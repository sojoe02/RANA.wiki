# Rana's API

In Rana there is a seperate API that allows agents and modules to interact with the Ranas C++ API libraries and the simulation core.

The API provides a number of functions that provides a wide range of functionality. It is highly recommended to develop modules to interact with the API in order to provide clean agent designs and error checks. If any of the API functions are invoked with invalid arguments Rana will throw an exception and halt the simulation.

There are two layers of API, one in which the API interacts directly with the core, such as the ones that add agents and stops a simulation. The other consists of separate classes that offers functionality such as storing shared values and collision detection grid.

## The API and Modules

[[]]

