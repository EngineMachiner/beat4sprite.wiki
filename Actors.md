## Functions

|       Value       |                         Description                        |                            Parameters                           |
| ----------------: | :--------------------------------------------------------- | :-------------------------------------------------------------- |
|           Actor() | Creates a special Actor object based off the engine one.   | 1. Optional parameters set that sets all the actor attributes.  |
|      ActorFrame() | Creates a special ActorFrame object.                       | 1. Command name to be queued.                                   |
|     mainCommand() | Adds sync to tweens and effects and object functions.      | 1. Actor object (self).                                         |
|    setFunctions() | Adds functions to the object.                              | 1. Actor object (self).                                         |

***

## Actor
A beat4sprite actor reads it's parameters to create the object from a class and use other parameters to build attributes.
It also handles song sync, update functions and has sync functions that are linked to the parameters.


***


## ActorFrame
It's basically like the beat4sprite Actor and has functions like play() and stop() to show and hide children.