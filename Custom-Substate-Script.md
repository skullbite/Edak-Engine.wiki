> [Empty Substate Script](https://github.com/Skullbite/Edak-Engine/wiki/Template-Scripts#custom-substate) - [Example Song Script](https://github.com/Skullbite/Edak-Engine/blob/edak/assets/substates/test/init.hxs)

Custom substate scripts create a custom substate.

## How to use

Make custom substate script at `assets/substates/<mysub>/init.hxs`, you can put your substates assets in the `<mysub>` folder too.

You can call your substate in a song script by using `game.openCustomSubState`.

ex: `game.openCustomSubState("<mysub>")`

## Variables
- `sub`: The current substate class. 
- `Paths`: Custom paths instance that only reads for files inside the `<mysub>` directory.
- `_Paths`: The global paths instance.

## Callbacks

### Required
- `create()`: The function where you initalize your substate, if an error occurs, your substate will close itself.
### Optional
- `update(elapsed:Float)`: Updates every frame.