Welcome to the beat4sprite wiki.

## Introduction

beat4sprite has **its own actors** and a **Builder** metaclass to create sets of synced animations based on **scripts**. The actors inherit the features of the game engine classes and tapLua's implementation. The main function of these actors is for their animation to be synced to the game current song beat.

## Builders

Builders create animations easily and simply based on scripts. A builder can contain sub builders inside it to stack animations one after another.

```lua
-- A simple builder. By default the script is Tile.lua for tiling sprites together fitting screen.

beat4sprite.Builder {

    Texture = "A_Folder_In_Resources/myTexture.png",

    ... -- Any attributes or properties I want the builder to have.

}

-- A set of builders in a builder...

beat4sprite.Builder {

    { Texture = "A_Folder_In_Resources/myTexture.png", ... }, -- Builder 1
    { Texture = "A_Folder_In_Resources/myTexture2.png", ... }, -- Builder 2
    { Texture = "A_Folder_In_Resources/myTexture3.png", ... } -- Builder 3

}

-- Some properties like Scale and Filter can be inherited by the nested builders.
```

They can be merged if compared using `merge()`.

`Load()` returns the animation.

```lua

beat4sprite.Builder.Load { -- Returns the animation and actors directly.

    Texture = "A_Folder_In_Resources/myTexture.png",

    ... -- Any attributes or properties I want the builder to have.

}

--- Another example...

local builder = beat4sprite.Builder { ... }

return builder:Load()

```

Builders have default values, but they can be changed writing a function to create custom Builders. Like the Retro builder function in [Builder.lua](https://github.com/EngineMachiner/beat4sprite/blob/master/Builder/Builder.lua):

```lua
local function Retro(input)

    local scale = SCREEN_HEIGHT / 240           input.Scale = scale           input.Filter = false             return Builder(input)

end
```

## Actors

- The actors can be found in [Actor.lua](https://github.com/EngineMachiner/beat4sprite/blob/master/Actor/Actor.lua) and their additional functions can be found in [Functions.lua](https://github.com/EngineMachiner/beat4sprite/blob/master/Actor/Functions.lua).

- Sprites additional functions can be found in [Sprite.lua](https://github.com/EngineMachiner/beat4sprite/blob/master/Actor/Sprite.lua).

- Functions related to frame to frame updates are at [Update.lua](https://github.com/EngineMachiner/beat4sprite/blob/master/Actor/Update.lua).

### Commands

[Commands.lua](https://github.com/EngineMachiner/beat4sprite/blob/master/Actor/Commands.lua) contains functions for animations that are cyclic (queue themselves forever) and they work as commands for the actor table.

```lua
local Commands = beat4sprite.Actor.Commands             local SpinX = Commands.SpinX

beat4sprite.Sprite { SpinCommand = SpinX } -- Sprite that will eventually spin forever.
```


