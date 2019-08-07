# Events

Any external action that the agent can perform, is called an event. Events are basically containers that hold all the relevant information required for the simulation core and the agents to interpret them correctly.  

Events are emitted by agents and processed by the simulation core with a high level of precision (see [[your first agent|your-first-agent]] and [[precision levels|rana-precision-levels]]). 

## Attributes

Event attributes and their description is listed below.

|Attribute	|Type		|Description |
|:-----------|:------------|:------------|
|id| 	Unsigned Integer |Event identifier, a runtime unique integer ID is provided via the simulation core.|
|propagationSpeed| Unsigned Integer|The speed the event propagates at in meters pr. second. Other agents will not perceive/receive the event until it has propagated to their position. A PropagationSpeed of 0 is equal to instant propagation|
|posX | Unsigned Float|The X coordinate the event originates from.|:
|posY | Unsigned Float|The Y coordinate the event originates from.|
|table | String |A serialized Lua table that can hold event specific data. |
|desc | String | A descriptor string that can help agents identify event types.|
|targetID | Unsigned Integer | Events can either be broadcast or targeted. If the targetID is 0 the event will be broadcast to all agents in the simulation.|
|targetGroup | Unsigned Integer | Agents can attach themselves to a group via the API, events can then be targeted at certain groups|

## Internal Events

Rana operates with so-called internal events. Every time an event is relevant for an agent an internal event is generated. E.g. if one event is broadcast in a simulation of 100 agents, 100 internal events are generated. Internal events can be viewed as threads that connects the events with the targeted agents. 

Internal events are lightweight structures that stores two things.

* A pointer to the event that generated them. 
* The time that denotes when the event has propagated to the targeted agents position. 

The user interface has a counter that shows the amount of internal events Rana has generated in the current active simulation. Depending on the task the amount of internal events can surpass a million easily, however a very high amount of internal events can indicate an optimization 'opportunity'.

Internal events are deleted from memory when they have activated the event at the relevant micro-step.