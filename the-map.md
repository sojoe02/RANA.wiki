# The 2 Dimensional Bitmap

In Rana there is support for a Map. This map is a 2 dimensional bitmap. The map can store information by setting the pixelvalues for channel red,green and blue. It is 24 bit resolution so each channel can have a value between 0 and 255.
By default 1 pixel is equal to 1[m], this can be changed by setting the `map scale` value in the interface. The `map scale` defines how many meters each pixel covers and is a floating point value.

An existing bitmap (png, jpeg etc.) can be loaded into the simulation. It is highly recommended not to use compressed images as channel values can be corrupted by compression.

## Illustration

The map can be used by an agent to generate a Lake environment, this can be useful if you have biological agents such as frogs that determines attractive calling perches by attributes in the environment E.g Natterjacks like to sit on the shore. The agent can the move around the map and read the map values to determine where the shore is.

[[images/rana_map_lake.png | width=400px]]


## The Map Manipulator Agent

To see an example of an agent that manipulates the map and reads information from it see [[map manipulation agent|map-manipulation]]



