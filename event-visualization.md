# Introduction

Events and their propagation are invisible entities in the live visualization. In a live simulation events are processed at agent level it would be very inefficient to process events at every section of the environment.

While it is possible for the user to generate some visual queues when an agent emits and receives an event, it is not really possible to visualize the event scape e.g. make it possible to see the soundscape of a frog chorus in terms of mating calls or see a ball flying through the air as expressed in an event.

Rana offers an interface for calculatation of a so-called `z` value. This value is be the representation of an intensity level for the event at a given position. `z` can be whatever the agent designer wants it to be. E.g. it can be sound intensity or the height of a thrown ball, it all depends on the event.

Below is an example of  very simple event visualization performed in Rana. It features 3 pingpong agents. The events of the pingpong agent travels at the speed of light an can thus be observed over time by.

* Calculating a `z` value for each section of the map (of a user defined resolution)
* Splitting the map into timeslices
* Define some suitable color palette for `z` values and play back those timeslices.

[[movies/visualizer_interface.gif]]

In the live simulation the only way the user get some idea of what was going on in regards to event emission and reception would be to inspect the output from the pingpong agents. But the visualizer provides a clear overview of what is going on in regards to events. It clearly show how agent 1 emits a ping while the other responds with pong events as expected by the agent design.

But we can do way more than that, the following chapters (which will appear within the next couple of weeks) will describe how the user can setup event visualization and design various types of event driven simulations, whose emergent properties can be seen via the visualization interface.

Rana's visualizer is still very much in the beta stage, so some bugs are still present.