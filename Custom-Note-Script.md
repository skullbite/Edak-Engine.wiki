> [Empty Custom Note Script](https://github.com/Skullbite/Edak-Engine/wiki/Template-Scripts#custom-note) - [Example Custom Note Script](https://github.com/Skullbite/Edak-Engine/blob/edak/assets/custom-notes/rainbow-note-idk.hxs)

Custom note scripts make custom notes. (guh)

## How to Use
Make a custom note script at `assets/custom-notes/<yourcoolnote>.hxs`, it's recommended you put your note assets somewhere in `assets/images/strums`.

If you've set it up properly your custom note should appear in the charting state, under the note tab.

## Variables
- `note`: the current note class, just a slightly extended FlxSprite, used to edit the note.

## Callbacks (All Optional)
In theory if you want a custom note without any graphical changes, you could just make an empty file.
- `loadSprite()`: Essentially a create callback. Load the graphics for your note here.
- `propertyOverride()`: Helper callback, if your note shows up incorrectly in the PlayState, you can fix it here.
- `update(elpased:Float)`: Called every frame.