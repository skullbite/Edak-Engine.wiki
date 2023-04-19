> [Empty Song Script](https://github.com/Skullbite/Edak-Engine/wiki/Template-Scripts#song-script-yeah-its-kinda-like-psych-engine-shut-up) - [Example Song Script](https://github.com/Skullbite/Edak-Engine/blob/edak/assets/preload/data/thorns/cutscene.hx)

## Info
You can make a global script by making a script at `scripts/<yourcoolscriptname>.hxs`. 

You can place a song exclusive script in `songs/<songname>/scripts/<yourcoolscriptname>.hxs`.

## Variables
- `game`: The active playstate instance.
- `Paths`: The global paths instance.
- `add(object:FlxBasic)`: Shorthand for `PlayState.instance.add`.
- `addToHUD(object:FlxBasic)`: Shorthand for `object.cameras=[PlayState.instance.camHUD];PlayState.instance.add(object);`.
- `addToTop(object:FlxBasic)`: Shorthand for `object.cameras=[PlayState.instance.camTop];PlayState.instance.add(object);`.
- `remove(object:FlxBasic)`: Shorthand for `PlayState.instance.remove`.
- `STOP`: A value that can be returned in most callback functions to stop the function from completing. This could be used to create your own functionality and visuals per-callback.

## Useful game variables
There are a few variables in the PlayState that can be useful in your song script depending on what you're looking to achieve.

- `game.moveHealthIcons`: Bool, if false, the health icons won't follow the health bar.
- `game.bopHealthIcons`: Bool, if false, the health icons won't bop.
- `game.moveCamera`: Bool, if false, the camera won't move with each `mustHitSection`.
- `game.forceCutscene`: Bool, if true, the game will show song cutscenes, even if not in story mode.
- `game.disableInput`: Bool, if true, the player's inputs will be disabled.
- `game.camZooming`: Bool, if true, the camera will bump.
- `game.bopSpeed`: Int, bumps the camera every X beats. (default: 4)
- `game.camBumpZoom`: Float, how hard the game camera bumps. (default: 0.015)
- `game.hudBumpZoom`: Float, how hard the hud bumps. (default: 0.03)

## Callbacks (All Optional)
- `create()`: Called after all song scripts are loaded.
- `cutscene()`: Called if available in any script and the game is in story mode. If you use this function in your script, you'll have to call `game.startCountdown()`.
- `createPost()`: Called when PlayState#create is complete.
- `countdownTick(tick:Int)`: Called on each countdown tick. 0=3, 2= start (it's probably better to use `onSongStart` instead.)
- `songStart()`: Called after the countdown is complete.
- `update(elapsed:Float)`: Called every frame.
- `updatePost()`: Called after PlayState#update is complete.
- `gameOver()`: Called when the player runs out of health or calls a reset. If you'd like to open a custom game over substate, do it here. This callback is done after the
- `gameOverStart()`: Called when the default game over substate opens. It can be accessed and altered via `GameOverSubstate.instance`.
- `gameOverUpdate(elapsed:Float)`: Called every frame on the default game over substate.
- `gameOverEnd()`: Called when the end function is called in the default game over substate.
- `pause()`: Called when the player pauses the game.
- `camMove(char:String)`: Called when a mustHitSection camera change is made. Char is either "dad" or "bf".
- `noteSpawn(note:Note)`: Called when a new note is created. Use to check `note.isSustainNote` to see if the note is a hold, and `note.mustPress` to see if it's the player's note or not.
- `opponentNoteHit(direction:Int, note:Note)`: Called when the opponent hits a note.
- `goodNoteHit(direction:Int, note:Note)`: Same as above but for the player.
- `noteMiss(direction:Int, ?note:Note)`: Called if the player misses a note. Note could be null if player doesn't use ghost tapping.
- `comboPop(rating:String, combo:Int, ?msTiming:Float)`: Called when a combo sprite is supposed to popup. If the rating is a miss, `msTiming` will be null.
- `endSong()`: Called when the song is about to end. If you use this function, be sure to call `game.endSong()`.
- `stepHit(step:Int)`: Called when a step is hit.
- `beatHit(beat:Int)`: Called when a beat is hit.