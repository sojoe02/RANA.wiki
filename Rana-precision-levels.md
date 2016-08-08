#Precision Levels

Rana handles agent actions at two different precision levels, 'macro' and 'micro'.

## Micro level

The micro-level is the precision with which the agent can perceive and react to events emitted by other agents.  Rana is designed to perform 'real-time' simulations. An event distribution precision level of `1e-6` enables the agent to perceive events with one millionth second precision. 

## Macro level
The macro-level is where all major actions are usually performed. Actions such as movement and initiation of events. Default is 1 millisecond precision. This is the step precision level of the agent.
