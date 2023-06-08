* Based on Update.lua

All these functions are used each frame or tick in the actor object's update function handled by the actor frame parent.

## beat4sprite.Update

|         Value       |                         Description                                               |                Parameters                |
| ------------------: | :---------------------------------------------------------                        | :--------------------------------------- |
| onRainbowFlashing() | Flashes many colors and does clock logic <br> and reads delta to sync to the song.     | 1. Actor object (self).                  |
|         onRainbow() | Handles rainbow() effect "offset" and "period" <br> for rainbow when using Fade parameter in Tile.lua. | <br> 1. Actor object (self). <br> 2. Effect offset <br><br>         |                            
|           rainbow() | beat4sprite custom rainbow function based on clocks, delta and beat4sprite parameters. | 1. Actor object (self).             |
|            common() | Function that calls beat4sprite default update functions.                         | 1. Actor object (self).                  |
|               set() | Sets the update functions for the actors.                                         | 1. Actor object (self).                  |
