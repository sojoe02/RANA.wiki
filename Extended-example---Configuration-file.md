# Simulation configuation file A-Z

The simulation configuration file works as the mail decider for what RANA needs to do. This includes which agents should be used, which parameters RANA, and the agents should use. This is split into three different tables which is then used by RANA. This section will go through how the three tables can be set.

# Agent table

Previously there have been a large focus on master agents in RANA, which are agents able to instantiate new agents. These are still able to work with this configuration file, and those new agents can also access the parameters here. 

There are two ways of instantiate agents.

```lua
agents={
    "/home/user/path_to_rana/lua_agents/18_microphone.lua", -- Will instantiate 1 agent
    "/home/user/path_to_rana/lua_agents/18_green.lua", 4,   -- Will instantiate 4 agents
}
```

If no number is following a agent path, only a single agent will be instantiated. If a number follows the path, that number of agents are instantiated.


# Parameter table

```lua
param = {
     {1},        -- Parameter '1', is a static parameter which is accessible by the agents.
     {1,100},    -- Parameter '2', going from 1 to 100, with step increments of 1.
     {1,0.1,10}, -- Parameter '3', going from 1 to 10, with step increments of 0.1.
}
```

The previous table shows the three different ways of using the parameter table. 
* Parameter 1: A static number
* Parameter 2: Table of two arguments, from 1 to 100, incremented by 1.
* Parameter 3: Table of three arguments, from 1 to 10, incremented by 0.1.

Below is an example of a parameter table.

```lua
param={
    {8001},                 -- Test number
    {1,10},                 -- Number of experiments per variable.
    {0.400,0.010,0.6001},   --T
    {0.015,0.002,0.0451},   --e
    {0.050,0.010,0.1501},   --r
    {0.05},                 --y
    {0.20},                 --s
    {0.06},                 --t
    {0.050},                --x
}
```

# (Advanced) Simulation table
When running RANA with a GUI there are multiple settings which the user can change. An explanation can be seen previously in the wiki [here.](https://github.com/sojoe02/RANA/wiki/Simulation-control-panel) 

Below is an example of the simulation table, with all the parameters of the RANA settings set. All the parameters are the default parameters of the simulation, meaning that the user can change these as seen fit, but in case the table is empty RANA will use the same parameters.

```lua
sim={
     eDistPrecision = 0.000001,
     stepPrecision  = 0.001,
     runTime        = 100,
     mapWidth       = 200,
     mapHeight      = 200,
     mapScale       = 1.0,
     simThreads     = 4,
}
```

In most cases it is only necessary to change the simThreads, and the runTime parameters. The simThreads should usually be the same as the number of threads available on the CPU. 

Elsewise it would be adviceable to leave the table empty as such:

```lua
sim={
}
```

# Example file

For completion here is the full simulation fill, which will instantiate a total of 5 agents. Which will run a RANA simulation for 100 seconds on four CPU threads, where all the parameters are tried ten times for a total of 450 simulations.

```lua
agents={
    "/home/user/path_to_rana/lua_agents/18_microphone.lua", -- Will instantiate 1 agent
    "/home/user/path_to_rana/lua_agents/18_green.lua", 4,   -- Will instantiate 4 agents
}
sim={
     eDistPrecision = 0.000001,
     stepPrecision  = 0.001,
     runTime        = 100,
     mapWidth       = 200,
     mapHeight      = 200,
     mapScale       = 1.0,
     simThreads     = 4,
}
param={
    {8001},                 -- Test number
    {1,10},                 -- Number of experiments per variable.
    {0.400,0.010,0.6001},   --T
    {0.015,0.002,0.0451},   --e
    {0.050,0.010,0.1501},   --r
    {0.05},                 --y
    {0.20},                 --s
    {0.06},                 --t
    {0.050},                --x
}
```