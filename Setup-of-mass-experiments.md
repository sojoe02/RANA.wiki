# Introduction

Currently a feature for doing large scale experiments in under development, but can be accessed through the branch development 
[here](https://github.com/sojoe02/RANA/tree/development). 

The essential part of this feature is being able to do either large scale parameter search, or experiments of agents with randomized parameters. 

This is done by having a single simulation configuration file, which have information of:
* Which agents to use, and how many. 
* Which parameters to use, or how many times each parameter should be tested.
* Advanced: RANA simulation specific information.

Utilizing a simulation configuration file, means it is not possible to simultaneously run RANA with a Graphical UI. The user should instead have agents write test specific data to files which can then be processed afterwards. 

## Example of simulation configuration file

This section will show a short example of a configuration file,

```lua
agents = {
     "/home/user/path_to_RANA/lua_agent/ping_pong_01.lua", 2, -- Path to the agent(s)
}
param = {
     {21},       -- Parameter '1', is a static parameter which is accessible by the agents.
     {1,100},    -- Parameter '2', going from 1 to 100, with step increments of 1.
     {1,0.1,10}, -- Parameter '3', going from 1 to 10, with step increments of 0.1.
}
sim = {
}
```

Here two ping pong agents are instantialized. 
* Parameter '1' is just a static parameter which is used as the test number. This is used for when saving data when the simulation is done for the path. 
* Parameter '2' is used to run the same simulation 100 times with the same parameters. This is to take that randomness into account. 
* Parameter '3' is in this case the interesting parameter, where the agent have a parameter which is changed from 1 to 10 with 0.1 increments. 

Running this configuration file, will yield a total of 1000 tests. 

### Console line command

To run this simulation configuration file, the RANA simulation must be run with the following command:

```cmd
/home/user/path_to_RANA/RANA_qt --nogui -f /home/user/path_to_RANA/sim_configs/example.lua
```

This will run RANA without the GUI, with the path to the configuration file. When RANA is done, it will yield a exit message. 

## Extended explanation of the configuration file.
The previous explanation yields a brief overview of how this feature works. The following under section will yield a more in-depth explanation and will show how the 'sim' table in the configuration file works. 

There will also be examples of how to let agents access the parameters.
