## Simulation configuration A-Z

# Agent inclusion 

To access the parameters, the agent needs to include the 'Shared'  library. Which is done by having the following line at the top of the agent file.

```lua
Shared = require "ranalib_shared"
```

# Agent access of parameters
If we take a short look at the param-table in the configuration file below, we can see that the comments says the parameters are named one-through-three. This is because depending on the ranking in the table, from top to bottom, the number of the parameter when trying to access the parameter change. 

```lua

param = {
     {1},        -- Parameter '1', is a static parameter which is accessible by the agents.
     {1,100},    -- Parameter '2', going from 1 to 100, with step increments of 1.
     {1,0.1,10}, -- Parameter '3', going from 1 to 10, with step increments of 0.1.
}

```

To access the static parameter, we need to write:

```lua
function example()
    staticNum = Shared.getNumber(1)
end
```

We write 1, in the getNumber function, because the static number was the first parameter in the parameter table. Likewise we can writeout all the parameters simply by iteration over the getNumber function.

```lua
function example()
    print("Parameters: ")
    for i = 1:3 do
         print("Value of parameter: "..i.." is ".. Shared.getNumber(i))
    end
end
```
Which will work for as long as we don't try to iteration out of bound of the parameter list, which will stop the simulation. 

# Agent clean-up

Here is an example of how to use the parameters as a way to save data from the agents, to unique files.

```lua
function cleanUp()

    tNum = Shared.getNumber(1) -- Test number
    eNum = Shared.getNumber(2) -- Experiment number
    p1   = Shared.getNumber(3) -- Parameter value

    -- File name, by using the ID, we ensure that no matter the number of agents
    -- that each file is unique for each simulation and experiment.
    file = io.open("path/agent_"..ID.."_"..tNum.."_"..eNum.."_"..p1..".csv", "w")

    -- Write some information to the file
    for i,v in pairs(evTable) do
        file:write(i..","..v.."\n")
    end

    file:close()

end
```

This could yield the files:

```
agent_1_21_1_1.csv
agent_1_21_1_1.01.csv
...
agent_1_21_100_10.csv
agent_2_21_1_1.csv
agent_2_21_1_1.01.csv
...
agent_2_21_100_10.csv
```

These would be trivial to iterate over in e.g. Matlab, Python or any other scripting language for data processing. 




