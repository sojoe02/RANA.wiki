# Detecting Other Agents

It is possible for agents to register themselves to a collision detection table by setting the `GridMove=true`. This will register the agents position to a collision detection table that allows for for other agents to detect their presence on the map.

Gridmovement is governed by a precision level which by default is 1 by 1[m], meaning the map get split into 1,1[m] squares. This precision level can be changed reinitializing the grid with a new scale via the `ranalib_gridmovement.reinitialize(scale)` function (scale is the square size in meters).

