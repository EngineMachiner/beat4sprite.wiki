* Based on Actor.lua

## Functions

|       Value       |                         Description                        |                            Parameters                           |
| ----------------: | :--------------------------------------------------------- | :-------------------------------------------------------------- |
|           Actor() | Creates and returns a special Actor object based off the engine one.   | 1. Optional beat4sprite parameters set that sets all the actor attributes.  |
|      ActorFrame() | Creates and returns a special ActorFrame object.                       | 1. Command name to be queued.                                   |
|     mainCommand() | Adds sync to tweens and effects and object functions.      | 1. Actor object (self).                                         |
|    setFunctions() | Adds functions to the object.                              | 1. Actor object (self).                                         |

## Functions that can be called by the object

|       Value       |                         Description                        |                            Parameters                           |
| ----------------: | :--------------------------------------------------------- | :-------------------------------------------------------------- |
|            init() | Initializes the actor depending on the class.              | 1. Actor object (self).                                         |
|    playCommands() | Plays all the commands according to the beat4sprite parameters.        | 1. Actor object (self).                                         |
|        getDelay() | Returns the delay according to the sprite states and song beat. | 1. Actor object (self).                                         |
|    getTweenRate() | Returns getDelay() * beat4sprite Parameter tween rate                          | 1. Actor object (self).                                         |
|   getEffectRate() | Returns getDelay() * EffectPeriod parameter data                   | <br> 1. Actor object (self). <br> 2. Optional effect name that reads the beat4sprite EffectPeriod parameter table values. <br><br>                       |


***

## Actor
A beat4sprite actor reads it's beat4sprite parameters to create the object from a class and to build attributes.
It also handles song sync, update functions and has sync functions that are linked to the parameters.


***


## ActorFrame
It's basically like the beat4sprite Actor and has functions like play() and stop() to show and hide children.