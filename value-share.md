# The Value Sharing Agent.

Agent with ID 1, will at random times transmit events containing keys for shared values. This is a short demonstration of how values can be shared across agents using the central register. 

This is not really a realistic scenario as the agent wanting to transmit values could just contain that information in the events themselves. However in more complex scenarios it would be likely that a multiple points of information could be shared using this method register or register keys could be pre-programmed.

## Storing the values

During the agents `takestep` function it will store various types of information at random. Do note that the agent stores the last table information as a concatenated string rather than a table (faster performance).

```Lua
takeStep()

	local Rand = l_getMersenneInteger(1,1000)
	local index
	if Rand == 1 and ID==1 then
	
		index = "table"
		Shared.storeTable(index, {1,2,4,5,6})
	 	Event.emit{description="table",table={index=index}}

	elseif Rand == 2 and ID==1 then
		
		index = "number"
		local number = l_getMersenneFloat(0,10)
		Shared.storeNumber(index, number)
		Event.emit{description="number",table={index=index}}

	elseif Rand == 3 and ID == 1 then

		index = "string"
		Shared.storeString(index, "Agent "..ID.." stored this string")
		Event.emit{description="string",table="{index=\""..index.."\"}"}
		
	end

end
```