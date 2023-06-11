
# Cyclic

Cyclic templates cycles through a number of beat4sprite actors.

They use the "Set" parameter table that contains parameters for these actors to be created, ordered and cycled through.

Each template may be different in action or motion.

### Parameters

|      Key     |                         Value                        |
| ----------------: | :--------------------------------------------------------- |
| Set | Parameters to be loaded and to cycle. The parameters can have a custom time cycle using the **CycleTime** key. |
| Cycle | Table - { <pre> Time - How long should the cycle last. <br> Offset - How off will it wait at first sleep. <br></pre> } |

## Actor.lua
Shows and hides the actors in the cycle instantly.

## Explode.lua
Sprites that explode from the center to the screen borders. 

* The **Angle**, **AmplitudeAngle** and **randomAmplitude** parameters control the template angles.
* The **Cross** parameter can skip sprites in the spreading matrix.

## Mask.lua
Makes a sandwich between sprites in a back layer and a front layer that have a mask. ( 1st005B as reference )

* The **Mask** parameter will be loaded with the mask texture.

## SplitScreen.lua
This template uses the File parameter with a table of paths instead.
Cycles sprites in a back layer static and sprites in the front that split in four pieces and move to the corners of the screen.

* The **Alphas** parameter should have a table with the indexes for files.
* The **Step** parameter (number) will show how the template load the files per index.

## Sprite.lua
It's a simplified script of Actor.lua that uses sprites instead of actors in a more direct way. It hot loads the files while queueing.

# Kaleidoscopes

Kaleidoscopes that have scrolling textures and have a very pretty symmetry.

The texture folder scripts contains the scripts to create the texture to be used in the polygon.

## Comb.lua
Hexagons mirrored between each other with textures similar to a comb.

## Single.lua
Kaleidoscope that can be defined by it's polygon shape and sides (3-10).

# SpaceEffects

Templates that do motion in the space.

## Bounce.lua
Makes sprites bounce and move in the depth.

## Line.lua
Sprites aligned that move in the depth.

## Particles.lua
Sprites randomly set in the depth that move across the screen in the xy axis.

## RoundTrace.lua
Sprites that move in depth positioned in a radius and can be moving in a spiral.

# WarpingEffects

Texture moving.

## Bob.lua
Bobs the texture of a sprite.

## Flag.lua
Moves the texture in a flag motion that can be either horizontally or vertically.

## IllusionX.lua
Extends the texture across the x axis back and forward.

## IllusionY.lua
Extends the texture across the y axis back and forward.

## Pulse.lua
Makes the texture pulse in and out.

## Spacing.lua
Makes the texture move and wiggle in a direction.

## Wag.lua
Wags the texture intensely.

# Other scripts

## LineXY.lua
Moves sprites through lines across the screen with a bit of offset.

## RandomBGA.lua
Picks and draws a random BGAnimation.

## RandomPos.lua
Draws sprites in different random positions and sizes all across the screen.

## SpecialMirror.lua
Draws the texture and makes it mirror against itself.

## SpiralStaticTrace.lua
Draws sprites in a spiral direction statically.

## Texture.lua
Creates a texture with parameters and uses Tile.lua for it's processing.

## Tile.lua

* Script that can tile sprites to each other in rows and columns. 
* Can scroll sprites in a custom way.
* Can mirror symmetrically.
* Make visibility patterns.
* Spin them in custom ways.
* Pulse them.
* Fade them with alpha smoothly.
* And much more!

## Wallbumps.lua
Bouncing DVD Logo Screensaver simulator. It puts a number of sprites and makes them bounce on the screen walls.
