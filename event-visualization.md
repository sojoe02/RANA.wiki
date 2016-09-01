# Introduction

Events and their propagation are an invisible entities in the live visualization. In a live simulation events are processed at agent level it would be very inefficient need to process an events at every section of the environment.

While it is possible for the user to generate some visual queues when an agent emits and receives an event, it is not really possible to visualize the event scape e.g. make it possible to see the soundscape of a frog chorus in terms of mating calls or see a ball flying through the air as expressed in an event.

Rana offers an interface for calculate a what I like to call a `z` value. Which can be the representation of an intensity level for the event at a given position. This `z` can be whatever the agent designer wants it to be. It can be sound intensity or the height of a thrown ball.

Below is an example of  very simple event visualization performed in Rana, that features 3 pingpong agents. The events of the pingpong agent travels at the speed of light an can thus be observed over time by calculating a `z` value for each section of the map (of a user defined resolution), splitting the map into timeslices, define some suitable color palette for `z` values and play back those timeslices.

[[movies/visualizer_interface.gif]]

In the live simulation the only way the user get some idea of what was going would be to inspect the output from the pingpong agents. But the visualizer provides a clear overview of what is going on. How agent 1 emits a ping and the other responds with pong events as expected by the agent design.