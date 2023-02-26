> [Empty Stage Script](https://github.com/Skullbite/Edak-Engine/wiki/Template-Scripts#stage) - [Example Stage Script](https://github.com/Skullbite/Edak-Engine/tree/edak/assets/stages/stage)

Stage scripts are used to create stages. 

## How to use
Make a stage script at `assets/stages/<stagenamehere>/init.hxs`, you can also put your stage assets in this directory.

Make your sprites and add them via `stage.add`.

## Variables
- `stage`: The current stage class (an extended `FlxTypedGroup`). Used to edit your stage.
- `stage.publicSprites`: A `Map` for public sprite variables. Add sprites here if you want to mess with them outside of the stage script.
- `stage.foreground`: A `FlxTypedGroup` that gets added after the rest of the sprites.
- `stage.infrontOfGf`: A `FlxTypedGroup` that gets added in front of girlfriend. (i hate limo so much)
- `stage.cameraDisplace`: An XY pair accessible via `stage.cameraDisplace.x` and `stage.cameraDisplace.y` that changes where the camera starts at on your stage.
- `Paths`: A custom paths instance that only reads for files inside the `<stagenamehere>` directory.
- `_Paths`: The global paths instance.
#### PlayState variables
- `PlayState.defaultCamZoom`: A float value for how zoomed in the camera is on your stage. (default: 1.05)
- `PlayState.curUi`: A string value for which ui type (strums, notes and combo) should be used. (Game comes with support for "normal" and "pixel")

## Callbacks

### Required
- `create()`: This is where you actually create all your stage variables.

### Optional
- `reposCharacters()`: A function called after bf (`PlayState.boyfriend`), gf (`PlayState.gf`) and dad (`PlayState.dad`) are created, use this function to reposition your characters.
- `stepHit(step:Int)`: Called every time a step is hit from the PlayState. Good for making background characters bop.
- `beatHit(beat:Int)`: Called every time a beat is hit from the PlayState.
- `update(elapsed:Float)`: Called every frame.