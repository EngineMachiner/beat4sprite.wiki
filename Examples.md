```lua
-- Taken from beat4sprite OutFox gameplay animation.

local SoundWaves = beat4sprite.Modules.SoundWaves

local Quad = SoundWaves.Quad() .. { OnCommand=function(self) self:Center():blend('add') end }

-- SoundWaves.Quad() is a function from the Soundwaves module and returns a coloured rectangle based on Soundwaves preferences.

return beat4sprite.Builder.Load {

    -- Sets the texture path and the front layer with a soundwaves quad at the front.
    Texture = "OutFox/SoundWaves/A 6x10.png",          Layers = { Front = Quad },

    -- Set the sprite animation starting from frame 1 to frame 60 and set the zoom.
    States = { First = 1, Last = 60 },          Zoom = 2.85

}
```