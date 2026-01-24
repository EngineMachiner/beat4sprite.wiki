beat4sprite has general settings. These are stored in the [config table](https://github.com/EngineMachiner/beat4sprite/blob/85e698ffbf4f396c07a0d0cc7f60f6a6a822823b/beat4sprite.lua#L16):
* The **ScrollSync** bool checks if the texture scrolling for tiled textures should be synced to the notefield speed.
* The **PreviewRate** float controls the tween speed for [bitEye](https://github.com/EngineMachiner/bitEye) previews.
* The **MorphLayers** integer sets the number of layers the non-shader morphing scripts will draw.
* The **Depth** table handles depth movement animation. The range values are internal and are a parameter for the depth movement. The FOV is the field of view.