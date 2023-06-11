
beat4sprite parameters are user inputs or instructions that can output different results.

These parameters are written as a Lua key-value table.

In this page you can find all the generic parameters, their descriptions and value types.

For specific parameters per template, check the [Templates](https://github.com/EngineMachiner/beat4sprite/wiki/Templates).

But first I'll describe what basic operations and functions parameters have alone and with each other.

## Operations

These operations are already defined in the parameters metatable (template) so I'm skipping the first parameter for this commands part.

### Commands operations

|      Function     |                         Description                        |                            Parameters                           |
| ----------------: | :--------------------------------------------------------- | :-------------------------------------------------------------- |
|      hasCommand() | Checks if the actual parameter set has that command and returns the index if it has it.      | 2. Command name.                                                |
|      addCommand() | Adds the command name to the parameter list.               | 2. Command name.                                                |
|   removeCommand() | Removes the command name in the parameter list.            | 2. Command name.                                                |

### Main operations

|      Function     |                         Description                        |                            Parameters                           |
| ----------------: | :--------------------------------------------------------- | :-------------------------------------------------------------- |
|          create() | Creates and links internals based off raw inputs.          | 1. Table with data.                                             |
| createInternals() | create() + returning directly internals instead of raw inputs. | 1. Table with data.                                         |
|            Load() | create() and returns the actors based on the internals.    | 1. Table with data.                                             |

### Operations between parameters

|      Function     |                         Description                        |                            Parameters                           |
| ----------------: | :--------------------------------------------------------- | :-------------------------------------------------------------- |
|           tweak() | Tweaks beat4sprite parameters using other parameters.     | <br> 1. Former beat4sprite parameters. <br><br> 2. Tweaks to be added. <br><br>                                             |
|            copy() | Returns a deep copy of a beat4sprite parameter or returns deep copy and tweaks it directly. | <br> 1. The parameters to be copied. <br><br> 2. Optional tweaks to be added. <br><br>                         |

## Generic parameters

Parameters that can be read by many templates generally.

|      Key     |                         Value                        |
| ----------------: | :--------------------------------------------------------- |
| File | The path of the file to be drawn. Mostly for sprites. |
| Script | A relative path to the template script to use. |
| tweenRate | Handles tweens speeds or rates. |
| EffectPeriod | Self-explanatory. |
| EffectMagnitude | Handles the effect magnitude with a 3 coordenates vector. |
| EffectOffset | Self-explanatory. |
| Color | Color or table with colors that can set a color once or set as fading effect color. |
| Rainbow | Colors the rainbow. |
| Blend | String with the blending type or true for 'add' blending. |
| Zoom | Handles zoom() |
| zoomXYZ | Handles zoom with a 3 coordenates vector. |
| Rotation | 3 coordenates vector for the element to be tweaked. |
| Spin | Tries to spin sprites or elements. |
| Alpha | Handles alpha on fading tweens or just as a one time alpha diffuse |
| Run | Function to be run in certain scope of the template for additional customs. |
| Backwards | Tries to do the sequence or motion backwards. <br> Not all templates have this one so check the template script. |
| numberOf | Handles the number of elements to appear. <br> Except for Tile.lua that does it with Columns and Rows parameters. |


