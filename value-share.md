# The Value Sharing Agent.

Agent with ID 1, will at random times transmit events containing keys for shared values of type `table`, `string` or `number`. This is a short demonstration of how values can be shared across agents using the central register. 

It is not really a realistic scenario as the agent wanting to transmit the data can just contain that data in the events themselves. However in more complex scenarios it would be likely that multiple points of information could be shared using this method. Furthermore register keys can be pre-programmed instead of shared via events.

## Storing the values

During the agents `takestep` function it will store various types of information at random. Do note that the agent stores the last table information as a concatenated string rather than a table for better performance. 

The agent requires `ranalib_shared`, `ranalib_statistic` and `ranalib_event`.

```Lua
takeStep()

	local Rand = Stat.randomInteger(1,1000)
	local index
	if Rand == 1 and ID==1 then
	
		index = "table"
		say("Agent:"..ID.." is submitting a table to shared ")
		Shared.storeTable(index, {1,2,4,5,6})
	 	Event.emit{description="table",table={index=index}}

	elseif Rand == 2 and ID==1 then
		
		index = "number"
		local number = Stat.randomInteger(0,10)
		say("Agent:"..ID.." is submitting number: "..number.." to shared ") 
		Shared.storeNumber(index, number)
		Event.emit{description="number",table={index=index}}

	elseif Rand == 3 and ID == 1 then

		index = "string"
		say("Agent:"..ID.." is submitting a string to shared ")
		Shared.storeString(index, "Agent "..ID.." stored this string")
		Event.emit{description="string",table="{index=\""..index.."\"}"}
		
	end

end
```

## Retrieving the values.

During the `handleEvent` function other agents will retrieve the information and output the content.

```Lua
function handleEvent(sourceX, sourceY, sourceID, eventDescription, eventTable)

	if eventDescription == "table" then
		local table = Shared.getTable(eventTable.index)
		say("Agent:"..ID.." got a table with values:"..table[1]..","..table[2]..","..table[3]..","..table[4])
	
	elseif eventDescription == "number" then
		local number = Shared.getNumber(eventTable.index)
		say("Agent:"..ID.." got a number which is "..number)

	elseif eventDescription == "string" then
		local string = Shared.getString(eventTable.index)
		say("Agent:"..ID.." got a string that says : "..string)

	end

end
```

###Output  
```
...
Agent:1 is submitting number: 1.1624314273855 to shared 
Agent:2 got a number which is 1.1624314273855
Agent:1 is submitting a string to shared 
Agent:2 got a string that says : Agent 1 stored this string
Agent:1 is submitting a table to shared 
Agent:2 got a table with values:1,2,4,5
Agent:1 is submitting number: 7.3056074856035 to shared 
Agent:2 got a number which is 7.3056074856035
...
```