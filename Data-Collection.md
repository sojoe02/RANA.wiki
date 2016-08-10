# The Oscillator, Collecting Data

This agent is a representation of a simple oscillator that has the following main attributes. 

* **T**. Time period, that determines how long each oscillation lasts.
* **e**. Variance, a stochastic value with a mean of 0, it is the variance of the time period.
* **r**. Fall-time, determines the time for the oscillations downward flank and thus it's peak time.

The oscillation value over time can be written as the following function.

[[images/oscillator_form.png|width=600px]]

## Context

This oscillator agent is interested in delivering an output to the user that allows for surveying the nature of the oscillation. 
 
Often in science animals communicating are modelled as interconnecting oscillators, therefore it is interesting in a multi-agent systems simulation to enable observation of how each individual performs.

## Agent Initialization

The agent will define a number of global variables that determines the oscillation period and setup the data set for the oscillation.

```Lua
-- data set
Olevels = {}
iteration = 1

-- Oscillator values:
T = 0.500 -- Time period.
e = 0.030 -- Period variance with mean of 0.
r = 0.100 -- falltime.
Tt = 0 -- active period targeted time. Peak is then equal to Tt-r
Tn = 0 -- active period time
peaked = false -- boolean helping with numeric resolution issues.

-- Import Rana lua libraries.
Event	= require "ranalib_event"
Core	= require "ranalib_core"
Stat	= require "ranalib_statistic"

```
The agent will input the first data point into the data table which is `0`. The total time for the first oscillation is calculated using the 'statistics' module.

```Lua
-- Init of the lua frog, function called upon initilization of the LUA auton.
function initializeAgent()

	Tt = T + Stat.randomMean(e,0)
	table.insert(Olevels, Core.time()..",".. 0) --insert the first piece of data into data table
	say("Oscillator agent #: " .. ID .. " has been initialized")
end
```

## The TakeStep Function

The step function defines the oscillation. 

* At every takeStep the agent will move the current period of the oscillation `Tn` forward by the `stepPrecision` defined in Rana.
* The agent will then compare the current period with the oscillation period `Tt` and `r` to determine whether the current period is done or if the oscillation has peaked. The boolean check is merely there handle the numeric imprecision with `Tn` versus `Tt`.
* At peak and new `Tt` the time of the oscillation will be stored in the data table.

```Lua
function takeStep()

	Tn = Tn + STEP_RESOLUTION

	if Tn >= Tt-r and peaked == false then
		Event.emit{description="Signal"}
		table.insert(Olevels, Core.time()..",".. 1)
		peaked = true

	end

	if Tn >= Tt then 
		Tt = T + Stat.randomMean(e, 0)
		Tn = 0
		table.insert(Olevels, Core.time()..",".. 0)
		say("Oscillator #"..ID.." Emitting signal at time: ".. Core.time().."[s]")
		peaked = false
	end

end
```

The agent will emit a signal event when it peaks, and write out the time of the signal (the floating precision is determined by the step precision).

### Output
```
Oscillator #1 Emitting signal at time: 0.473[s]
Oscillator #1 Emitting signal at time: 0.992[s]
Oscillator #1 Emitting signal at time: 1.464[s]
Oscillator #1 Emitting signal at time: 1.959[s]
Oscillator #1 Emitting signal at time: 2.458[s]
Oscillator #1 Emitting signal at time: 2.941[s]
...
```

## CleanUp, Writing the Data Table to a File.

The data table will be written to a comma separated file in columns containing `iteration`, `time` and `oscillation level`.

```Lua
function cleanUp()
	if ID == 1 then
	--Write the oscillation data to a csv file.
		file = io.open("data"..ID..".csv", "w")
		for i,v in pairs(Olevels) do
			file:write(i..","..v.."\n")
		end
		file:close()
	end
	say("Agent #: " .. ID .. " is done\n")
end
```

## Data Postprocessing

The data file is then loaded up in Gnumeric[[1](#myfootnote1)] or any other data processing tool (Excel, R etc.).

### Output

The oscillation data plot from Gnumeric.

[[images/oscillator_plot.png | width=600px]]

## Final Remarks

This is an example of how the agent can collect data on it's own performance and store it for post-processing by other tools.

In more complex scenarios with many active agents it might be more prudent to actually design data collecting agents that either intercepts broadcast events (like microphones) or let each agent collect data and transmit it via events to the data collector that can then perform the appropriate analysis.

 <a name="myfootnote1">[1]</a> http://www.gnumeric.org/