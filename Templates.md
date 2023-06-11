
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

* The "Texture" folder scripts contains the scripts to create the texture to be used in the polygon.

* The **RadialScroll** parameter is true by default and loads the texture that spins in the kaleidoscope.
* The **Sides** parameter is the number of sides for the polygon.
* The **TexturePosition** parameter is a 2 coordenates vector table that offsets the kaleidoscope texture.
* The **Velocity** parameter is a 3 coordenates vector table, 'x' and 'y' being the texture scrolling and 'z' the spinning.


## Comb.lua
Hexagons mirrored between each other with textures similar to a comb.

## Single.lua
Kaleidoscope that can be defined by it's polygon shape and sides (3-10).

# SpaceEffects
Templates that do motion in the space.

* The **Shade** parameter is a color of colors that controls depth colors. If there is depth movement then this parameter is a table with 2 colors.
* The **Move** parameter is the name of the movement. Can be "In" or "Out" by default.

## Bounce.lua
Makes sprites bounce and move in the depth.

## Line.lua
Sprites aligned that move in the depth.

* The **Type** parameter is the name of the movement type and can be set to "Line" for a different type of motion.
* The **Setting** parameter is an number index that runs one of the settings functions in the template script. I'd suggest to not touch this unless you know what you're doing.
* The **Direction** parameter is a 2 coordenates vector that display the line of elements aligned. This parameter is ignored if the movement type is "Line".
* The **Flat** parameter is a bool that flattens the sprite appearance.

## Particles.lua
Sprites randomly set in the depth that move across the screen in the xy axis.

* The **Move** parameter for this one is a 2 coordenates vector.
* The **StaticAngle** parameter sets an angle for the template.
* The **spinAngle** parameter is the angle to rotate.
* The **Curve** parameter handles the angled curve.

## RoundTrace.lua
Sprites that move in depth positioned in a radius and can be moving in a spiral.

* The **StaticAngle** parameter is a number that sets a static angle for the sprites.
* The **SpinSprite** parameter is the angle for the sprite to rotate.
* The **mainRotation** parameter sets the static angle for the template.
* The **Slices** parameter sets the number of elements in the radius.
* The **Waves** parameter sets the number of waves next to each other.
* The **Type** parameter is the movement type and can be set to "Whirl" or "Spiral".
* The **Skip** parameter is a bool that will try to skip sprites by their states.
* The **Clockwise** parameter is a bool that changes the direction.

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
